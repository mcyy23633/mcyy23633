# Location — Humanoid AI / Vision / Wearable Robotics

> Building a general-purpose humanoid AI: an agent that understands, remembers, plans, and acts in the physical world — wearable as an exoskeleton, standalone as a robot assistant.

- 🔬 Research focus: **humanoid AI agents**, **computer vision (YOLO)**, **wearable robotics**, and **multi-agent systems**.
- 🦾 Currently building: a dual-mode machine — worn rehabilitation exoskeleton ⇄ standalone humanoid assistant.
- 👁️ Vision line: ship detection generalised to people, objects and equipment, with 3D digital-twin modelling.
- 🤖 Agent line: a five-agent local team with dedicated model providers, file-based acceptance, and failure handoff — measured, not claimed.
- 📍 Building in Taiwan. Open to chat about humanoid AI, vision, and wearable robotics via GitHub Issues.

## Projects & Products

| Project | What it is | Status |
| --- | --- | --- |
| [ai-research](https://github.com/mcyy23633/ai-research) | Humanoid AI research hub: vision platform, thesis, multi-agent management, evolution tracks | Active, weekly updates |
| Vision platform | Detector → Tracker → Decision; ByteTrack people/objects; edge deployment profile | In ai-research |
| Automatic ship monitoring | YOLO26 retraining of a ship-monitoring thesis; modern-recommendations track | mAP50 97.16% |
| Universal scan | Browser YOLO + simultaneous 3D modelling / digital twin, multi-phone scanning | Public demo |
| [ai-smart-glasses](https://github.com/mcyy23633/ai-smart-glasses) | DIY AI smart glasses: camera, voice, wearable display | 2024 → ongoing |
| Multi-agent management | Five local agents, dedicated keys, false-completion analysis, delivery-rate measurement | Paper-grade note |
| [Unity ARPG demo](https://github.com/mcyy23633/Unity_ARPG_DEMO_version_teaching) | Unity teaching project; original cyber-pixel survivor game in Early Access preparation | Teaching / game |

## Research & Publications

| Work | Result | Link |
| --- | --- | --- |
| YOLO26n ship detection (clean dataset) | mAP50 **97.16%**, mAP50-95 80.55%, Recall 92.43% | ai-research notes/thesis |
| YOLO26n + video pseudo-labelling | mAP50 **97.09%**, Recall **95.36%** | ai-research notes/thesis |
| YOLOv4 zero-shot baseline | AP50 88.20% (not fine-tuned, not comparable) | [YOLOv4](https://github.com/mcyy23633/YOLOv4) |
| Multi-agent management | Delivery rate 2/5 → 5/5 after tool-call repair; failure taxonomy | ai-research notes/multi-agent-management.md |
| Dataset | Location/universal-scan (CC BY 4.0) | Hugging Face |

## Architecture

Vision (YOLO26 · tracking · depth) → Agent core (understand · memory · plan) → Body (exoskeleton / humanoid · VLA control), with AR glasses as wearable interface and a 3D digital twin feeding back into planning.

## Stack

Python · YOLO / OpenCV · Jetson-class edge AI · Unity / C# · LabVIEW · C · OpenClaw multi-agent

## Roadmap

1. **Now** — vision platform weekly progress; generalise detection to people, objects, equipment.
2. **Next** — edge deployment; SO-ARM101 teleoperation and VLA imitation learning.
3. **Then** — dual-mode exoskeleton ⇄ humanoid assistant.
4. **Long term** — human + AI merged advantages: wearable intelligence.

## Principles

- Real experiments over claims: every number links to a reproducible record.
- File-based acceptance for agents: replies are not evidence, files are.
- Safety gate: low-confidence perception never triggers physical action.
- Research notes in Traditional Chinese, English versions for key papers.

---

*Research updates land weekly — see [ai-research](https://github.com/mcyy23633/ai-research).*
