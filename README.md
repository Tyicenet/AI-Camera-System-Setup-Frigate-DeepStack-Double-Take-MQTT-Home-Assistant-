# AI-Camera-System-Setup-Frigate-DeepStack-Double-Take-MQTT-Home-Assistant-
Fully explained walkthrough for a smart AI-powered camera system using Docker containers in Ubuntu LXC containers on Proxmox. Designed so anyone — even without prior experience — can follow and succeed.
## ✅ System Overview (Each service runs in its own Docker container)

| Component | Role | IP / URL | Notes |
| --- | --- | --- | --- |
| **Frigate** | Detects objects (like people) | `http://192.168.8.163:5000` | Needs RTSP camera + optional MQTT |
| **DeepStack** | Facial recognition engine | `http://192.168.8.217:5000` | Registers + matches faces |
| **Double Take** | Bridge between Frigate & DeepStack | `http://192.168.8.228:3000` | Stores faces, sends to DeepStack |
| **MQTT Broker** | Communication between containers | `mqtt://192.168.8.168:1883` | Frigate & Double Take use it |
| **Home Assistant** | Automations + Notifications | `http://192.168.8.143:8123` | Triggers alerts on unknown faces |

Pi cam: rtsp://192.168.8.201:8554/cam

## 🔧 Container Overview

| CTID | Container Name | Purpose |
| --- | --- | --- |
| 100 | `double-take` | Face labeling + UI |
| 101 | `deepstack` | AI facial recognition engine |
| 102 | `frigate` | Motion detection + MQTT Broker |
| 103 | `homeassistant` | Automation + notifications |

---

## 🧱 Step 0: Create & Prepare Ubuntu Containers

> Do this on your Proxmox host, not inside a container.
> 

### 0.1 Create LXC Containers

1. In the Proxmox UI:
    - Click **Create CT**
    - Use **Ubuntu 22.04 LXC template**
    - Assign the **CTID** and **hostname** from the table above
    - Set:
        - 2–4 CPU cores
        - 4–6 GB RAM
        - 10–20 GB storage
        - Bridged network (to LAN)
2. Enable **nesting** for Docker:

```bash
pct set 100 -features nesting=1
pct set 101 -features nesting=1
pct set 102 -features nesting=1
pct set 103 -features nesting=1

```

---

### 0.2 Install Docker in Each Container

Do this inside **every CT**:

```bash
apt update && apt install docker.io -y

```

---

## 💬 Step 1: Install MQTT (CT 102 - `frigate`)

> MQTT lets Frigate notify other services when motion or faces are detected.
> 

### 1.1 Create Config File

Inside CT 102:

```bash
mkdir -p /opt/mosquitto/config
nano /opt/mosquitto/config/mosquitto.conf

```

Paste this:

```
listener 1883 0.0.0.0
allow_anonymous true

```

---

### 1.2 Run Mosquitto in Docker

```bash
docker run -d \
  --name mosquitto \
  -v /opt/mosquitto/config/mosquitto.conf:/mosquitto/config/mosquitto.conf \
  -p 1883:1883 \
  -p 9001:9001 \
  eclipse-mosquitto

```

### ✅ Troubleshooting:

- If **Double Take** can’t connect to MQTT, make sure:
    - It’s using the **correct IP of CT 102**
    - The broker is set to `0.0.0.0` listener
    - You’ve exposed the port `1883`

---

## 📷 Step 2: Install Frigate (CT 102 - `frigate`)

> Frigate detects people in a live camera feed and publishes events via MQTT.
> 

### 2.1 Create Docker Volumes + Network

```bash
docker network create frigate_network
mkdir -p /opt/frigate/config /opt/frigate/storage

```

---

### 2.2 Run Frigate Container

```bash
docker run -d \
  --name frigate \
  --network frigate_network \
  -v /opt/frigate/config:/config \
  -v /opt/frigate/storage:/media/frigate \
  -p 5000:5000 \
  -p 1935:1935 \
  --privileged \
  --restart unless-stopped \
  ghcr.io/blakeblackshear/frigate:stable

```

---

### 2.3 Create Frigate Config

```bash
nano /opt/frigate/config/config.yml

```

Paste this:

```yaml
mqtt:
  enabled: true
  host: 192.168.8.168
  port: 1883
  topic_prefix: frigate

logger:
  default: debug

detectors:
  cpu:
    type: cpu

cameras:
  office_cam:
    ffmpeg:
      inputs:
        - path: rtsp://192.168.8.201:8554/cam
          input_args:
            - -analyzeduration
            - '10000000'
            - -probesize
            - '10000000'
            - -rtsp_transport
            - tcp
          roles:
            - detect
    detect:
      width: 1280
      height: 720
      fps: 15
    snapshots:  # <== this was incorrectly aligned before
      enabled: true
      timestamp: true
      bounding_box: true
      retain:
        default: 1
        objects:
          person: 1

```

---

### 2.4 Check Frigate UI & Logs

```bash
docker logs -f frigate

```

Web UI: [http://192.168.8.163:5000](http://192.168.8.163:5000/)

---

## 🤖 Step 3: Install DeepStack (CT 101 - `deepstack`)

> DeepStack receives images from Double Take and recognizes faces you’ve previously registered.
> 

### 3.1 Run DeepStack

Inside CT 101:

```bash
docker run -d \
  --name deepstack \
  -e VISION-FACE=True \
  -v deepstackdata:/datastore \
  -p 5000:5000 \
  --restart unless-stopped \
  deepquestai/deepstack

```

---

### 3.2 Test API

```bash
curl http://localhost:5000/v1/vision/face

```

You should get a JSON response. If not:

```bash
docker logs -f deepstack

```

---

## 🧠 Step 4: Install Double Take (CT 100 - `double-take`)

> Double Take captures faces from Frigate’s events and sends them to DeepStack for identification.
> 

### 4.1 Create Folders

```bash
mkdir -p /opt/double-take/config /opt/double-take/storage

```

---

### 4.2 Run Double Take

```bash
docker run -d \
  --name double-take \
  -p 3000:3000 \
  -v /opt/double-take/config:/app/config \
  -v /opt/double-take/storage:/app/storage \
  --restart unless-stopped \
  jakowenko/double-take

```

---

### 4.3 Create Config

```bash
nano /opt/double-take/config/config.yml

```

Paste:

```yaml
mqtt:
  enabled: true
  host: 192.168.8.168  
  port: 1883  
  
frigate:
  url: http://192.168.8.163:5000
  mqtt: true 

detectors:
  deepstack:
    url: http://192.168.8.217:5000
    timeout: 60

recognition:
  confidence: 60
  unknown_threshold: 60
  match_faces: true
  save_unknown: true        # ✅ Keeps only unknown faces
  save_matches: false       # 🚫 Deletes faces it already knows

cameras:
  office_cam: {}

```

---

### 4.4 View UI & Logs

```bash
docker logs -f double-take

```

Web UI: [http://192.168.8.228:3000](http://192.168.8.228:3000/)

---

## 🧍 Step 5: Register Known Faces to DeepStack

> Known faces are stored in Double Take and uploaded to DeepStack for recognition.
> 

### 5.1 Upload Photos

Create a folder:

```
/opt/double-take/storage/known/john/

```

Put face images of “John” inside that folder.

---

### 5.2 Run Registration Script

You can run this from anywhere on your network:

```python
#!/usr/bin/env python3
import os, requests

known_dir = "/opt/double-take/storage/known"
url = "http://192.168.8.217:5000/v1/vision/face/register"

for person in os.listdir(known_dir):
    person_path = os.path.join(known_dir, person)
    for img in os.listdir(person_path):
        path = os.path.join(person_path, img)
        with open(path, "rb") as f:
            res = requests.post(url, files={"image": f}, data={"userid": person})
            print(f"Registered {person}/{img}: {res.status_code}")

```

Save as `register_faces.py` and run:

```bash
python3 register_faces.py

```

---

## 📣 Step 6: Set Up Home Assistant Automation (CT 103 - `homeassistant`)

> Alert when someone unknown is detected by Frigate + DeepStack.
> 

### 6.1 Create Automation in HA YAML:

```yaml
alias: '🚨 Unknown Person Detected'
trigger:
  - platform: state
    entity_id: sensor.office_cam_face_recognition
    to: 'unknown'
action:
  - service: notify.notify
    data:
      message: '⚠️ Unknown person detected in the office!'

```

---

## 🧪 Troubleshooting Checklist

| Service | Command | Use Case |
| --- | --- | --- |
| Frigate | `docker logs -f frigate` | RTSP issues, MQTT problems |
| Mosquitto | `docker logs -f mosquitto` | Port bind, broker failures |
| DeepStack | `docker logs -f deepstack` | Bad image, low match rate |
| Double Take | `docker logs -f double-take` | MQTT errors, config problems |

---

## ✅ Final Network Flow Summary

1. **Frigate** sees a person → sends MQTT event
2. **Double Take** receives the event → captures face
3. **DeepStack** compares face to known people
4. **Double Take** sends match info → Home Assistant gets notified
5. **Home Assistant** sends alert if unknown

---

You now have a full, modular AI camera setup ready to run in Proxmox — with facial recognition, motion detection, MQTT messaging, and smart home alerts.
