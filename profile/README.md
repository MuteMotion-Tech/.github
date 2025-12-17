# MuteMotion Tech – Software Architecture for Motion Sickness Mitigation

## 1. Mission and Context

MuteMotion Tech specializes in the development of software solutions designed to mitigate motion sickness in handheld gaming platforms. Our work is focused on providing a comfortable and accessible gaming experience, addressing an unexplored gap in the current market.

## 2. Architecture and Ownership Model

Our software architecture follows an **Open Core** model, which is aligned with best practices in Software Engineering (specifically NFR-6.4: Portability) and market sustainability.

### Core Component Separation:

* **Core Engine (`mutemotion-core`)**: This component contains the proprietary vestibular compensation algorithm. It houses the central, platform-agnostic logic.
    * **Status of Ownership**: **Proprietary (Prior Art)**. The source code and header files are maintained in a private repository as a sealed Black Box.

* **Shim (`mutemotion-steam-shim`)**: This component is the platform-specific integration code. It handles elements such as the `systemd` service, `libinput` reading, and Gamescope *overlay* rendering.
    * **Status of Ownership**: **Open Source** (MIT License). It is actively maintained by the community to ensure platform compatibility.

This architectural separation is crucial for the project's longevity, allowing for expansion to new platforms (e.g., Windows, Android) without compromising the integrity and intellectual value of the central Core algorithm.

## 3. Contact and Licensing

For all inquiries regarding the **licensing of the Core Engine**, technical partnerships, or any other Intellectual Property matters, please use the formal business development contact channels.