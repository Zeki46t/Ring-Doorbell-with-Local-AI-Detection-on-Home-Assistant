# Ring Doorbell with Local AI Detection on Home Assistant

Get a short, plain-English description of who or what triggered your Ring camera, without a Ring Protect subscription and without sending images to a cloud AI.

When the camera detects motion or the doorbell is pressed, Home Assistant:

1. Asks the camera for a fresh snapshot (via `ring-mqtt`)
2. Saves it locally
3. Sends it to a local vision model running in Ollama
4. Pushes the description (with the picture) to your iPhone
5. Stays quiet if the model sees nothing notable

## How it works

```
Ring camera -> ring-mqtt -> MQTT broker -> Home Assistant -> Ollama (vision model) -> phone notification
```

- **ring-mqtt** exposes the Ring camera to Home Assistant over MQTT, including a snapshot entity. Snapshots come through ring-mqtt, so the built-in Ring integration's subscription-gated snapshot call is not used.
- **Mosquitto** is the MQTT broker.
- **Ollama** runs a vision-capable model (for example a llava-family model) through Home Assistant's AI Task integration.

Video and analysis stay on your network. Ring's cloud is still involved in delivering camera events and snapshots.

## Requirements

- Home Assistant (this was built on a Container install, 2026.11)
- A Ring camera or doorbell
- An MQTT broker (Mosquitto)
- Docker, for ring-mqtt
- Ollama with a **vision-capable** model, set up as an AI Task entity in Home Assistant
- The Home Assistant mobile app on your phone

## Setup

### 1. MQTT broker

Install Mosquitto anywhere on your network. Use `mosquitto.conf.example` as a starting point. Mosquitto 2.x only listens locally by default, so the config needs an explicit listener. Prefer a username and password over anonymous access.

### 2. ring-mqtt

1. Copy `compose.yaml` and `ring-mqtt-config.example.json` onto your Docker host.
2. Save the config as `ring-mqtt-data/config.json` and set `mqtt_url` to your broker.
3. Authorize ring-mqtt with your Ring account once, using the token step in the [ring-mqtt README](https://github.com/tsightler/ring-mqtt).
4. Start it: `docker compose up -d`

> Inside a container, `localhost` is the container itself. Use the broker's real IP or hostname in `mqtt_url`.

### 3. Home Assistant

1. Add the **MQTT** integration and point it at your broker (hostname or IP only, no `mqtt://` prefix).
2. Your Ring camera should appear with these entities (names vary by camera):
   - `binary_sensor.front_door_motion`
   - `binary_sensor.front_door_ding`
   - `button.front_door_take_snapshot`
   - `camera.front_door_snapshot`
3. Add the media folder settings from `configuration.yaml.example` to your `configuration.yaml`, then **fully restart** Home Assistant.
4. Create the automation from `automation.yaml`, replacing the placeholder notify service and entity IDs with yours.

## Gotchas we hit

- **Ring Protect error on snapshots.** The built-in Ring integration's snapshot needs a subscription. Use the ring-mqtt snapshot entity instead.
- **`Could not resolve media item` for `media-source://camera/...`.** That only resolves to a stream. Save a still image with `camera.snapshot`, then attach the file from local media.
- **`Cannot write to ... access to this path is not allowed`.** Add the folder to `allowlist_external_dirs` and do a full restart, not a reload.
- **Automation not firing.** If you also created a Generic Camera for the RTSP stream, turn off its "Preload camera stream" option or delete it. It can hold the stream open and interfere.
- **Two notifications per event.** Triggers need `to: "on"`, otherwise they also fire when the sensor clears.
- **Blank or wrong image.** Make sure the Ollama model supports images.
- **Stale picture.** The automation presses the Take Snapshot button, then waits (up to 20 seconds) until the snapshot's `timestamp` attribute changes before saving it. Check that `camera.front_door_snapshot` has a `timestamp` attribute under Developer Tools, States. If your entity does not, the wait simply times out and the automation continues, so replace it with a fixed `delay` of 5 to 10 seconds.

## Privacy and security

- Do not commit your ring-mqtt `ring-state.json` or `config.json`. They contain a Ring refresh token and possibly broker credentials.
- Keep the MQTT broker off the public internet and use a password.
- The files here use placeholders for IP addresses, device IDs and notify service names.

## Files

| File | Purpose |
| --- | --- |
| `automation.yaml` | The Home Assistant automation |
| `compose.yaml` | Docker Compose for ring-mqtt |
| `ring-mqtt-config.example.json` | ring-mqtt config template |
| `mosquitto.conf.example` | Mosquitto config template |
| `configuration.yaml.example` | Media folder settings for Home Assistant |
| `.gitignore` | Keeps secrets out of the repo |

## Credits

- [ring-mqtt](https://github.com/tsightler/ring-mqtt)
- [Eclipse Mosquitto](https://mosquitto.org/)
- [Ollama](https://ollama.com/)
- [Home Assistant](https://www.home-assistant.io/)

## License

MIT. See [LICENSE](LICENSE).
