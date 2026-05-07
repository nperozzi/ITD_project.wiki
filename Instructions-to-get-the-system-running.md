# Setup:
## Get things running:
### Start server (frontend, backend, database, mqtt broker)
1) Go to the repo´s root folder.
2) Build Docker Compose: `bun run compose:build`
3) Run Docker Compose: `bun run nx run esl-project:up`
4) Open UI in browser: `http://localhost:4200/`

### Start tag
1) Upload the Arduino code to the tag.
2) If the tag is running correctly, you will see the display being updated.

### Start gateway
0) __Clone the gateway part of the repo into the Pi__. See section below. You only need to do this once.
1) __Build gateway container:__ In the Pi, go to the repo´s root folder and run `bash ./apps/gateway/build_gateway.sh`
2) __Get your computer IP in the network__. See instructions below.
3) In the Pi, go to the repo root folder and do `export MQTT_BROKER=<your-computers-ip-address>`
4) Run `bash ./apps/gateway/run_gateway.sh`
4) If the gateway is connected to the tag and the backend, you should see:
```
- Gateway connected to tag: True
- Gateway connected to Backend
```

#### Clone the gateway part of the repo into the Pi
```
git clone --filter=blob:none --no-checkout <your-repo-url>
cd <your-repo-name>
git sparse-checkout init --cone
git sparse-checkout set apps/gateway
git checkout gateway
```
#### Get your computer IP in the network
1) In you computer, open a terminal and run `ipconfig`
2) Copy the IPv4 address under the Wi-Fi or Ethernet adapter.