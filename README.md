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
- **Stale or late picture.** The automation presses Take Snapshot and waits 5 seconds. Ring can still serve a snapshot it already had, and motion often fires before the subject is in view, so see the limitations below. Adjust the `delay` to taste.

## Known limitations

This setup works, but it is a workaround for not having Ring Protect, and it has real limits:

- **Snapshots can be old or early.** Without a subscription Ring may hand back an image it already had, and the motion sensor often fires before a person is in frame. Expect some pictures that miss the subject.
- **Live view was not a reliable replacement.** Waking the live stream and grabbing a frame was slow (about 10 seconds), drained the battery faster, and was unreliable in testing.
- **Motion events can stop arriving.** Over a long stretch ring-mqtt can stop receiving events from Ring until it is restarted or updated, and snapshot requests may time out. Keeping ring-mqtt up to date and checking its logs helps.
- **Motion Duration blocks repeat triggers.** The motion sensor stays On for the configured Motion Duration (180 s by default) and ignores new movement during that time. Lower `number.front_door_motion_duration` to catch more events, at the cost of more battery use.
- **Waiting on the snapshot timestamp was tried and dropped.** The `timestamp` attribute only records when ring-mqtt fetched the image, so it does not prove the picture is fresh.
- **Still cloud-dependent.** Ring's servers deliver events and snapshots. Only the AI analysis is local.

For genuinely fresh images and fully local detection, a camera with native RTSP or ONVIF support paired with [Frigate](https://frigate.video/) is the cleaner route.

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
