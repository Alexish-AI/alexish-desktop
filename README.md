# Alexish Desktop

**English** · [Русский](README.ru.md)  |  [Alexish AI](https://github.com/Alexish-AI)

Alexish Desktop is an AI companion that appears on your desktop as a photorealistic, full-body character. The character can change posture and express emotion without saying a word.

**Status** · Working visual engine prototype. The first public release is in development for Windows.

## Between replies

> You pause to check a design before continuing the conversation. The character shifts their weight, settles into a new pose and waits while you work.

The visual engine runs independently of speech. It selects a movement from a library of prepared clips and finds a transition from the current pose.

## How playback works

- The Windows client displays the character against a transparent background. You can drag the character to another part of the screen.
- The CPU plays the clips in real time. Playback requires no GPU inference or live video generation.
- A cache with a fixed memory budget holds the clips needed for playback. The full library stays on disk.

## What’s planned

- Connect a local or cloud language model. With a local model, you’ll be able to chat offline without sending messages to a cloud service.
- Give the companion long-term memory and a personality you can customize.
- Support English and Russian.

| Platform | Status |
| --- | --- |
| Windows | In active development |
| Linux | Planned |
| macOS | Longer-term plan |

## Feedback and contact

[Discussions](https://github.com/Alexish-AI/alexish-desktop/discussions) · [Ask a question](https://github.com/Alexish-AI/alexish-desktop/discussions/new?category=q-a) · [Suggest an idea](https://github.com/Alexish-AI/alexish-desktop/discussions/new?category=ideas) · [Report a bug](https://github.com/Alexish-AI/alexish-desktop/issues/new)

For private inquiries and business proposals, email [contact@alexish.ru](mailto:contact@alexish.ru).

---

*Alexish Desktop is proprietary commercial software. This repository contains the project overview. The source code and character assets remain private.*

[Official website](https://alexish.ru) · Copyright © 2026 Alexish AI. All rights reserved.
