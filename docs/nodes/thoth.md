# Thoth – AI Inference

AI computer: runs language models and speech recognition at home.

| | |
|---|---|
| Hardware | GMKtec EVO-X2 |
| Processor | AMD Ryzen AI Max+ 395 with Radeon 8060S graphics |
| Memory | 64 GB, shared between CPU and GPU |
| Cooling | External fan on a smart plug |

## Role

All AI models run here. Voice recordings, camera images and questions stay in the
house; only the words of a [web search](../services.md#web-search-by-voice) go out.

| Service | Purpose |
|---|---|
| Ollama, `gemma4:26b` | Main language model |
| Ollama, `bge-m3` | Embeddings for document search |
| Whisper, `medium-int8` | Speech to text for live commands |
| Whisper, `large-v3` | Exact transcripts, at night or on request |
| Kokoro | Text to speech, the voice of Metis |
| Piper | Text to speech, in reserve |
| Argos | Recognises faces and objects for the robot arm, runs on the processor |

## Memory for the GPU

The BIOS reserves only the 2 GB minimum for graphics. The GPU takes the rest
from shared memory when it needs it. Kernel parameters:

```text
amd_iommu=off ttm.pages_limit=16777216
```

## Fan control

1. Thoth sends its CPU temperature to Home Assistant over MQTT.
2. Home Assistant switches the fan on at 60 °C and off at 55 °C.
3. The Nous dashboard shows the state and explains why the fan is running.

The gap of 5 °C stops the fan from switching on and off all the time.
