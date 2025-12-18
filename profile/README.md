# MuteMotion Tech | Vestibular Research Initiative

**MuteMotion Tech** is an independent research entity dedicated to mitigating kinetosis (motion sickness) in high-performance handheld computing environments.

## 🧠 System Architecture

Our research utilizes a strictly decoupled **Core/Shim** architecture to ensure algorithmic integrity and cross-platform portability.

* **MuteMotion Core Engine:** A proprietary C++ library (`mutemotion-core.lib`) containing inertial transformation algorithms and sensory-synchronization logic. 
    * *Status: Restricted / Proprietary Research.*
* **SteamOS Integration Shim:** An open-source implementation designed to bridge the Core Engine with the Valve Steam Deck hardware via Gamescope and libinput.
    * *Status: Open Source (MIT License).*

## 🚀 Projects & Validation

The current implementation phase focuses on **Project MuteMotion (SteamOS)**, serving as a technical proof-of-concept for real-time overlay injection in Linux-based handhelds.

## 📬 Contact & Licensing

For technical inquiries regarding the Core Engine API or licensing for Windows/Android-based implementations:

- **Lead Researcher (Astro):** [astro@n0t.space](mailto:astro@n0t.space)
- **Founding Architect (_AstroN0T):** [astro@n0t.space](mailto:astro@n0t.space)

---
© 2024-2025 MuteMotion Tech. All rights reserved..
