# Location — Humanoid AI / Vision / Wearable Robotics

> Building a general-purpose humanoid AI: an agent that understands, remembers, plans, and acts in the physical world — wearable as an exoskeleton, standalone as a robot assistant.

![Focus](https://img.shields.io/badge/Focus-Humanoid%20AI-blue)
![Vision](https://img.shields.io/badge/Vision-YOLO26-green)
![Edge](https://img.shields.io/badge/Edge-Jetson%20Thor-orange)
![Language](https://img.shields.io/badge/Docs-繁體中文%20%2F%20English-lightgrey)

## What I build

| Line | What it is | Evidence |
| --- | --- | --- |
| 🤖 Humanoid AI research | From transistors and digital logic to agents, VLA and humanoid control | [ai-research](https://github.com/mcyy23633/ai-research) |
| 👁️ Vision platform | Detector → Tracker → Decision, ship detection generalised to people/objects, 3D digital twin | [vision-platform](https://github.com/mcyy23633/ai-research/tree/main/notes/vision-platform) |
| 🚢 Automatic ship monitoring | YOLO + AIS + QGIS research, retrained with modern models | [thesis notes](https://github.com/mcyy23633/ai-research/tree/main/notes/thesis) |
| 🕶️ AI smart glasses | 2024 wearable: SIM connectivity, vision, gesture control | [ai-smart-glasses](https://github.com/mcyy23633/ai-smart-glasses) |
| 🎮 Game development | Unity teaching demo and an original cyber-pixel survivor game in Early Access preparation | [Unity_ARPG_DEMO](https://github.com/mcyy23633/Unity_ARPG_DEMO_version_teaching) |
| 🛠️ Engineering notes | LabVIEW, C, OpenCV practice records | [labview-notes](https://github.com/mcyy23633/labview-notes) · [C-training](https://github.com/mcyy23633/C-training) · [opencv](https://github.com/mcyy23633/opencv) |

## Architecture

```mermaid
flowchart LR
    A["👁️ Vision<br/>YOLO26 · tracking · depth"] --> B["🧠 Agent core<br/>understand · memory · plan"]
    B --> C["🦾 Body<br/>exoskeleton / humanoid · VLA control"]
    B --> D["🕶️ Wearable interface<br/>AR glasses · voice"]
    A --> E["🌐 Digital twin<br/>3D model · QGIS position"]
    E --> B
    C --> F["🏥 Real-world use<br/>rehabilitation · assistance"]
```

## Selected results

| Work | Result |
| --- | --- |
| YOLO26n ship detection (clean dataset) | mAP50 **97.16%**, mAP50-95 80.55%, 52.89 FPS |
| YOLO26n + video pseudo-labelling (8,831 train images) | mAP50 **97.09%**, Recall **95.36%** (+2.93 pp), weakest class ship_4 Recall 77.6% → 85.1% |
| YOLOv4 zero-shot baseline | AP50 88.20% (COCO-pretrained, CPU, not fine-tuned) |
| Universal scan | Browser YOLO26 + simultaneous 3D modelling, QGIS position, multi-phone scanning, 3D-print export |
| Dataset | [Location/universal-scan](https://huggingface.co/datasets/Location/universal-scan) on Hugging Face (CC BY 4.0) |

## Roadmap

1. **Now** — vision platform weekly progress; generalise detection from ships to people, objects and hospital equipment.
2. **Next** — edge deployment on Jetson-class hardware; SO-ARM101 teleoperation and VLA imitation learning.
3. **Then** — dual-mode machine: worn rehabilitation exoskeleton ⇄ standalone humanoid assistant.
4. **Long term** — human + AI merged advantages: wearable intelligence that supports the most tasks and overcomes difficulties.

## Principles

- Real experiments over claims: every number here links to a reproducible record.
- Safety gate: low-confidence perception never triggers physical action.
- Open research notes in Traditional Chinese, with English versions for key papers.

---

*Currently building in Taiwan. Research updates land weekly — see [ai-research](https://github.com/mcyy23633/ai-research).*
