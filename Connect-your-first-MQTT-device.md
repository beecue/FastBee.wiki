[← Wiki Home](Home)

This guide shows you how to send a temperature reading from MQTTX to
FastBee Community Edition v2 and verify it in the web console.

## Before you begin

- Follow the [Community Edition installation guide](https://www.fastbee.cn/doc/open/v2/install/)
  and make sure you can sign in to the FastBee web console.
- Install [MQTTX](https://mqttx.app/) or use another MQTT 3.1.1 client.
- Make sure your MQTT client can reach the FastBee server on TCP port `1883`.
  FastBee Community Edition includes an MQTT broker.

## 1. Create a product and a test device

1. In **Product Management**, create a product that uses MQTT.
2. In the product's thing model, add a property named **Temperature** with
   the identifier `temperature` and a numeric data type that accepts decimals.
3. Publish the product, then create a device under that product in
   **Device Management**.
4. Record the product ID, device number, user ID, and MQTT credentials.
   Use the numeric product ID from the product details and copy the device
   number exactly as it appears in FastBee.

## 2. Connect MQTTX

Create a connection in MQTTX using the settings below. The client ID
format shown here applies to **Simple Authentication**.

| Setting | Value |
| --- | --- |
| Host | The hostname or IP address of your FastBee server |
| Port | `1883` by default |
| MQTT version | `3.1.1` |
| Client ID | `S&<deviceNum>&<productId>&<userId>` |
| Username | The MQTT username configured in FastBee |
| Password | The corresponding MQTT password |

Replace the angle-bracket placeholders with your actual values, then click
**Connect**. If your product uses encrypted authentication, follow the
[MQTT access guide](https://www.fastbee.cn/doc/en/open/v2/quickstart/mqtt.html)
for the corresponding connection settings.

## 3. Publish a temperature reading

For the full device startup sequence, send the device information first to
`/<productId>/<deviceNum>/info/post`. Use the device information payload
documented in the [MQTT access guide](https://www.fastbee.cn/doc/en/open/v2/quickstart/mqtt.html).

Then publish the following message. Replace `<productId>` and `<deviceNum>`
in the topic with the same values you used in the client ID. Keep the
leading slash.

**Topic**

```text
/<productId>/<deviceNum>/property/post
```

**Payload**

```json
[
  {
    "id": "temperature",
    "value": "23.8",
    "remark": ""
  }
]
```

Send the payload as a JSON array. The `id` must match the thing model
identifier, and the `value` is sent as a JSON string.

## 4. Check the reading in FastBee

In the web console, open **Device Management**, select your test device,
and look under its thing model data. The temperature should show `23.8`.

Publish the same payload again with `"value": "24.1"` and check that the
reading updates. This confirms that FastBee is receiving new messages
from your MQTT client.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| MQTTX cannot reach the broker | Confirm the server address and verify that TCP port `1883` is reachable from the machine running MQTTX. |
| The broker rejects the connection | Check the MQTT credentials, the authentication mode, and the order of values in the client ID. |
| MQTTX connects, but the reading is missing | Check the leading slash, product ID, and exact device number in the topic. Confirm that the product is published and the payload `id` is `temperature`. Check the device logs for clues. |

Once the reading updates in FastBee, use the same reporting flow with your
own MQTT-capable device or gateway.

[Community Edition documentation](https://www.fastbee.cn/doc/open/v2/) ·
[Report an issue](https://github.com/kerwincui/FastBee/issues)