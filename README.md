# Steady — AI-Assisted Fall Detection & Caregiver Alerts

**LA Hacks AI Hackathon 2026 | Collaborative hardware + AI prototype**

**My role:** Hardware prototyping, sensor testing, and embedded-system integration support  
**Focus:** ESP32-CAM · ESP32-S3-BOX-3 · MAX30102 · hardware troubleshooting  
**Original team source code:** [avlah1/steady](https://github.com/avlah1/steady)

> **About this repository:** This is my personal engineering case study of a team project. It documents the hardware I worked on, the team's demonstrated results, the technical challenges we encountered, and potential improvements. The original team's repository contains the shared implementation; this is not a claim of sole authorship.

## 1. The Problem

An older adult living alone may fall and be unable to reach a phone or ask for help. A monitoring system could help recognize a possible fall, check whether the person needs assistance, and notify a caregiver when appropriate.

Our goal at LA Hacks AI 2026 was to prototype that workflow using relatively accessible embedded hardware and an AI-assisted voice interface.

## 2. Our Solution

Steady combines four capabilities:

1. **Camera-based fall detection:** An ESP32-CAM streams video to a computer running MediaPipe-based pose analysis.
2. **Voice check-in:** After a suspected fall, an ESP32-S3-BOX-3 asks whether the person is okay and records a spoken response.
3. **Response interpretation:** A backend uses speech-to-text and AI-assisted response classification to determine whether to close the incident or escalate it.
4. **Caregiver notification:** Telegram alerts provide a way for a caregiver to acknowledge a request for help.

The prototype is intended to support caregiver awareness, **not** replace emergency services or function as a validated medical device.

## 3. System Architecture

```text
ESP32-CAM
    | Wi-Fi video stream
    v
Laptop: MediaPipe pose / fall-detection worker
    | Suspected-fall event
    v
Backend: incident state machine
    | Prompt / audio exchange
    v
ESP32-S3-BOX-3  <------>  Backend speech + AI processing
    | "Are you okay?"          (Whisper + Claude in the team codebase)
    | Spoken response
    v
Backend evaluates response
    |
    +---- "I'm okay" -----------------> Resolve incident
    |
    +---- Needs help / unclear -------> Telegram caregiver alert
                                           |
                                           v
                                     Caregiver acknowledges
                                           |
                                           v
                                   BOX-3: "Help is coming"

Separate hardware experiment (NOT integrated into the backend):
MAX30102 -> Arduino IDE -> heart-rate / SpO2 readings
```

The shared software architecture and decision rules are documented in the [team repository](https://github.com/avlah1/steady). The team design sends fall events rather than raw camera video to the backend.

## 4. My Personal Contributions

### ESP32-CAM: video streaming and hardware setup

- Set up and tested ESP32-CAM video streaming over Wi-Fi.
- Verified that a teammate's computer could receive the camera feed.
- Worked through device connection and network communication issues that can prevent a camera and laptop from reaching each other.
- Supported the camera-side hardware testing needed for the team's computer-vision pipeline.

**Result:** The ESP32-CAM produced a working live stream for the team prototype. The MediaPipe fall-detection logic was a collaborative team component, not something I developed alone.

### MAX30102: independent physiological sensor testing

- Connected and tested a MAX30102 optical sensor.
- Obtained heart-rate and estimated blood-oxygen (SpO2) readings in the Arduino IDE.
- Evaluated the sensor as a possible additional input to a future monitoring system.

**Result:** Standalone sensor readings worked. The MAX30102 data was **not** incorporated into the backend or the final incident-decision pipeline during the hackathon. These prototype readings were not medically validated.

### ESP32-S3-BOX-3: hardware and voice-integration testing

- Helped test and troubleshoot the ESP32-S3-BOX-3 as the project's voice interaction device.
- Participated in validation of its microphone/speaker interaction with the backend.
- Investigated device setup and hardware communication issues during integration.

**Result:** The team achieved a working **spoken input → backend/AI processing → spoken output on BOX-3** loop. This was a collaborative integration accomplishment; I was not the sole implementer of the voice firmware or AI backend.

### Servo and additional microcontroller experiments

- Experimented with servo-based camera movement using available microcontrollers, including ESP32-S3 and Arduino UNO R4 hardware.
- Investigated power availability, wiring, and communication problems.
- Explored whether camera positioning could improve monitoring coverage.

**Result:** The servo was not fully integrated into the running fall-detection system. These tests informed our understanding of power and integration constraints.

## 5. What We Demonstrated

| Feature | Hackathon outcome | Attribution / notes |
| --- | --- | --- |
| ESP32-CAM live Wi-Fi streaming | **Working** | Hardware setup and testing I contributed to |
| MediaPipe pose-based fall detection | **Working** | Team-developed vision logic; tested with falls and non-fall movements |
| ESP32-S3-BOX-3 bidirectional voice interaction | **Working** | Team integration; I contributed device testing |
| Backend speech processing and response interpretation | **Working** | Primarily teammates' backend / AI work |
| Telegram caregiver notifications and acknowledgment | **Working** | Primarily teammates' backend / notification work |
| Camera-to-voice-to-caregiver demonstration | **Reported working in the team's source repository** | Team-level outcome, not solely my implementation |
| MAX30102 heart-rate / SpO2 acquisition | **Working separately** | My sensor testing; not connected to backend |
| Servo-controlled camera tracking | **Not fully integrated** | Prototyping and troubleshooting only |
| Fully integrated medical-vitals-based escalation | **Not implemented** | Future improvement, not a hackathon deliverable |

**Testing note:** We exercised different body positions and movements to help distinguish suspected falls from activities such as leaning, squatting, or lying down. We did **not** establish a formal detection accuracy, sensitivity, specificity, or clinical reliability metric.

## 6. Engineering Challenges and What I Learned

### A. Networking between embedded devices and laptops

Streaming video from the ESP32-CAM required compatible Wi-Fi connectivity between the camera and receiving computer. Venue networking and device isolation complicated local communication.

**Lesson:** Validate device IP addresses, network membership, and a minimal data exchange early. An isolated camera test does not guarantee successful end-to-end streaming.

### B. Integrating components that work independently

The camera stream, pulse-oximeter measurements, voice device, and backend each required different communication interfaces and test procedures.

**Lesson:** Demonstrate each module independently, then verify interface contracts and data flow between modules before adding features.

### C. Power and servo control

Servo experimentation raised questions about power delivery, controller compatibility, and stable operation alongside other hardware.

**Lesson:** Plan current requirements and power distribution before assuming a peripheral can share an existing board or USB power source.

### D. Separating successful tests from product readiness

A hackathon demonstration does not establish continuous reliability or safety in real homes.

**Lesson:** A trustworthy engineering report should distinguish a working proof of concept, partially integrated hardware, and features that are still proposals.

## 7. Next Steps

If I continue developing the hardware side of Steady, I would prioritize:

1. **Reliable sensor-to-backend communication:** Add a defined interface for MAX30102 readings, with signal-quality checks and clear limits on interpretation.
2. **Power architecture:** Measure peak current draw and design a stable supply for the camera, voice device, and any actuator.
3. **Improved camera placement:** Evaluate whether servo motion is actually beneficial, then test it without disturbing video streaming.
4. **Repeatable validation:** Record test conditions, fall/non-fall cases, false alarms, network interruptions, and recovery behavior.
5. **Privacy and safety:** Keep the system transparent about how camera data is processed and avoid presenting prototype measurements as medical diagnoses.

## 8. Team Collaboration and Credits

Steady was a **team project** built for LA Hacks AI Hackathon 2026.

- **My contributions:** ESP32-CAM setup and video-stream testing, MAX30102 sensor tests, ESP32-S3-BOX-3 testing, and servo/power troubleshooting.
- **Andrew:** Backend, AI workflow, and Telegram notification functionality.
- **Clara:** Interface/display and BOX-3 audio-related work, plus team coordination and demonstration support.
- **Quentin:** MediaPipe pose/fall-detection work and physical movement testing.

Some subsystems were completed collaboratively, and the division above describes primary areas of work rather than exclusive ownership.

**Full team code, configuration, and technical documentation:**  
[github.com/avlah1/steady](https://github.com/avlah1/steady)

## 9. Repository Scope

This personal repository is intended for my project documentation, engineering notes, and any original hardware test artifacts I choose to publish. To inspect or run the team's implementation, use the original repository linked above rather than treating this documentation repository as a standalone application.

---

*Project: LA Hacks AI Hackathon 2026 · Engineering focus: embedded systems, sensors, hardware/software integration.*
