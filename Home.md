# FastBee Community Edition

FastBee Community Edition is a self-hosted, open-source IoT platform for
connecting MQTT devices, collecting telemetry, and monitoring device status
from a web console.

It includes a built-in MQTT broker, so you can connect your first device
without setting up a separate broker. You can deploy the platform with Docker
Compose and try it with an MQTT client or a device such as an ESP32.

## What you can do

- **Connect MQTT devices.** Register a device, configure its connection, and
  check its status in the web console.
- **Define a device model.** Describe the properties, functions, and events
  that your device exposes.
- **Collect and monitor telemetry.** Send readings such as temperature or
  humidity and view the reported values in FastBee.
- **Process device messages.** Use rule scripts to transform messages to
  match your device's data format.

## Start with one device

1. Follow the [Community Edition installation guide](https://www.fastbee.cn/doc/open/v2/install/)
   to deploy FastBee with Docker Compose.
2. Open the web console and create a product and a device.
3. Connect an MQTT client or an MQTT-capable device using the connection
   settings and credentials for that device.
4. Publish a sample reading and confirm that it appears in FastBee.

For a first test, try sending a single temperature reading. Once you can see
it in the web console, you can repeat the same flow with your own device.

## Documentation and support

- [Community Edition documentation](https://www.fastbee.cn/doc/open/v2/)
- [English repository README](https://github.com/kerwincui/FastBee/blob/master/README.en.md)
- [Source code and license](https://github.com/kerwincui/FastBee)
- [Report an issue](https://github.com/kerwincui/FastBee/issues)
- [Connect your first MQTT device](Connect-your-first-MQTT-device)

If you run into a problem, include your FastBee version, deployment method,
and the steps to reproduce it. For device connection issues, include the
device model or MQTT client you used. Remove passwords, tokens, and other
credentials before posting.
