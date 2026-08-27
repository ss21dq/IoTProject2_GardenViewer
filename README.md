# IoTProject2_GardenViewer

**Md Sadiq — 240454T**

An edge-AI garden monitor. A XIAO ESP32S3 Sense runs an image-classification model
on-device, publishes its inference results over MQTT, and a browser dashboard renders
the live camera frame, the per-class confidences and the rest of the garden's sensors.

## What it detects

Five classes, trained on Kaggle image datasets in Edge Impulse:

`bee` · `bird` · `butterfly` · `man` · `woman`

Wildlife tells you what is visiting the garden; the two person classes drive the
intruder alert.

## The model

| | |
|---|---|
| Platform | Edge Impulse → transfer learning, deployed via SenseCraft AI |
| Final dataset | 500 images (100 per class), 80/20 train/test |
| Training cycles | 20 |
| Learning rate | 0.005 |
| Image size | 160×160 |
| Batch size | 128 |
| Test accuracy | **96.97%** |

An earlier run on the full 2275-image set at 96×96 and a 0.001 learning rate reached
83.9%. Cutting to 100 images per class, raising the learning rate and raising the input
resolution gained **+4.7 points** while training faster — the source images are high
resolution, so the larger input size was worth the cost.

Public Edge Impulse project: https://studio.edgeimpulse.com/public/1078663/live

On device the model is noticeably slower than it was on a laptop webcam, defaults to
`bird` when nothing is in frame, and confuses the two genders on certain poses.
Adjusting the confidence threshold did not resolve it.

## Dashboard

`dashboardv7.html` — a single self-contained file, no build step. Open it in a browser.

It connects to `mqtt.chiambucket.com` over WebSockets and subscribes to:

- `sadiq_iotproject1` — DHT22, MQ135, PIR, LDR, rain and soil-moisture readings
- `sscma/v0/gardenviewer/tx` — SenseCraft AI inference results

Nine sensor cards with sparklines and status pills, plus a tenth AI card holding the
camera feed and its confidence readout. Garden light (with colour picker), sprinkler
and fan each publish `on` / `off` / `auto` back to their own retained topic.

### Reading the AI payload

SSCMA-Micro puts classification results on the wire as `[score, target_index]` pairs —
`"classes":[[100,1]]` — not the named-key form the SenseCraft website shows. Target
indices map alphabetically: `0=bee, 1=bird, 2=butterfly, 3=man, 4=woman`. The frame
arrives base64-encoded and is painted onto a canvas with `drawImage()`.

### Intruder Alert

While on, any `man` or `woman` reading above **80%** confidence turns the AI card red
and displays *Intruder Alert*.

### Night Vision

A prototype rather than real IR: the canvas is filtered to 120% brightness, 120%
contrast and 200% saturation, and the garden LED strip is switched on at the same time.

## Setup

Full walkthrough with screenshots is in `IoTProj2_Sadiq_Instructions.docx`. Short form:

1. Download `iotproject2_sadiq.tflite`.
2. In SenseCraft AI → Workspace → **XIAO ESP32S3 Sense**, connect the board.
3. **Upload Model**, pick the `.tflite`, then **Invoke**.
4. **Output → MQTT → Configuration**: set your own SSID and password; host
   `mqtt.chiambucket.com`, port `1883`, clientId `gardenviewer`. Save, then **Send**.
5. **Apply**, then **Send** to start streaming.
6. Open `dashboardv7.html` — it should connect on its own.

## Files

| File | |
|---|---|
| `dashboardv7.html` | The dashboard — MQTT client, sensor cards, AI camera panel |
| `iotproject2_sadiq.tflite` | Trained model for the XIAO ESP32S3 Sense |
| `IoTProj2_Sadiq_Instructions.docx` | Setup guide with screenshots |
| `IOTProject2_Sadiq.pptx` | Project presentation — training runs, results, features |

Demo video: https://www.youtube.com/watch?v=_wI_A0MrOIU
