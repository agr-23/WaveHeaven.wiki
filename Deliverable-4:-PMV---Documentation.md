# 1. Project requirements.

| Requirement ID | Requirement Description | Developed | Sprint |
|----------------|--------------------------|-----------|--------|
| **FR01: Microphone access** | IF the system is allowed to access the microphone, THEN the system SHALL PROVIDE the user WITH THE ABILITY TO enable or disable the microphone manually. <br>**Test:** Verify if the user can enable/disable microphone access from the system settings. | YES 🙂 | 1 |
| **FR02: Audio Enhancement** | WHEN external noise levels increase, THEN the system SHALL BE ABLE TO adjust the volume automatically TO compensate for the change. <br>**Test:** Simulate an increase in background noise and verify that the system raises the volume proportionally. | YES 🙂 | 1 |
| **FR03: Automatic Volume Adjustment** | IF the volume is adjusted automatically, THEN the system SHALL ensure the volume changes are gradual TO avoid sudden transitions. <br>**Test:** Observe volume changes during automated adjustments to ensure smooth transitions. | YES 🙂 | 1 |
| **FR04: One-Tap Presets** | IF the user changes the sound settings, THEN the system SHALL PROVIDE categories like "Music," "Podcasts," or "Calls" TO adapt the sound profile. <br>**Test:** Manually switch between sound categories and verify changes in adaptation. | YES 🙂 | 1 |
| **FR05: Hearing Risk Notifications** | IF the user IS exposed TO high volume levels FOR more than 10 minutes, THEN the system SHALL PROVIDE hearing risk notifications TO alert the user IF AND ONLY IF the exposure exceeds 85 dB. <br>**Test:** Simulate audio exposure at 90 dB for 15 minutes and verify that the system generates a notification warning the user of hearing risks. | YES 🙂 | 1 |
| **FR06: Sound Profiles** | The system SHALL PROVIDE the user WITH THE ABILITY TO create and save custom sound profiles for different listening environments. <br>**Test:** Create custom sound profiles and verify that they can be applied to different scenarios. | YES 🙂 | 2 |
| **FR07: Equalizer Adjustment** | The system SHALL PROVIDE an equalizer WITH THE ABILITY TO adjust frequencies manually for custom sound profiles. <br>**Test:** Test the manual adjustment of frequencies and verify the effects on sound. | YES 🙂 | 2 |
| **FR08: Hearing Test Integration** | The system SHALL PROVIDE the user WITH THE ABILITY TO conduct periodic hearing tests and adjust sound settings accordingly. <br>**Test:** Verify that hearing tests can be completed and sound adjustments occur as recommended. | YES 🙂 | 2 |
| **FR09: Balance Control** | The system SHALL PROVIDE a balance control TO adjust the audio output between the left and right channels. <br>**Test:** Verify that adjusting the balance slider correctly shifts the sound between the left and right speakers or headphones. | NO ☹️ | N/A |
| **FR10: Multi-Channel Audio Routing** | The system SHALL support dynamic routing of multiple audio channels for flexible processing. <br>**Test:** Connect both types of headphones and ensure seamless functionality. | NO ☹️ | N/A |
| **FR11: Bluetooth Device Support** | The system SHALL BE ABLE TO connect and synchronize audio WITH external sound systems like smart speakers. <br>**Test:** Pair the system with smart speakers and ensure synchronized sound. | NO ☹️ | N/A |
| **FR12: Open API Standard** | IF external applications need to integrate, THEN the system SHALL PROVIDE APIs TO allow interaction with its features. <br>**Test:** Verify the proper functioning of APIs with third-party apps. | YES 🙂 | 3 |
| **FR13: Browser Extension** | WHEN users access audio content through a browser, the system SHALL PROVIDE a browser extension TO enhance the audio experience directly from the browser. <br>**Test:** Install the browser extension and check its functionality during audio playback. | YES 🙂 | 3 |
| **FR14: Sleep Mode** | IF the system is inactive for a certain period, THEN the system SHALL BE ABLE TO enter a low-power sleep mode automatically. <br>**Test:** Allow the system to remain idle and verify that sleep mode activates after a set time. | YES 🙂 | 4 |
| **FR15: User Profiles** | AFTER completing the initial setup, the system SHALL CREATE a user profile, capturing preferences such as listening habits, preferred volume levels, and usage patterns. <br>**Test:** Verify that upon completing the initial setup, the system creates a profile with the user's preferences and usage data. | YES 🙂 | 2 |
| **FR16: Party Mode** | WHEN multiple users are listening together, the system SHALL PROVIDE a "Party Mode" TO optimize the audio settings for group listening. <br>**Test:** Activate Party Mode and verify enhanced audio distribution. | YES 🙂 | 4 |
| **FR17: Report Generation** | AFTER each session, the system SHALL PROVIDE personalized statistics and hearing health tips TO the user. <br>**Test:** Check if the system provides recommendations based on recent listening behavior. | YES 🙂 | 2 |
| **FR18: Cloud Synchronization** | IF the user has multiple devices, THEN the system SHALL PROVIDE the ability to synchronize audio across those devices. <br>**Test:** Test playback across multiple devices to ensure proper synchronization. | YES 🙂 | 4 |
| **FR19: Volume Normalization** | WHEN there is a sudden spike in the audio input, the system SHALL BE ABLE TO automatically normalize the volume to a safe level. <br>**Test:** Simulate an unexpected volume increase and confirm that the system normalizes it immediately. | YES 🙂 | 3 |
| **FR17.2: Tips Based on Statistics** | AFTER each session, the system SHALL PROVIDE hearing health tips TO the user. <br>**Test:** Check if the system provides recommendations based on recent listening behavior. | YES 🙂 | 2 |

# 2. System design.

## 2.1. Deployment View
![Deployment Diagram - WaveHeaven drawio (4) drawio (1)](https://github.com/user-attachments/assets/f0c38ac8-6cec-4403-a4de-8590c58e5822)

## 2.2. Implementation View
![Diagrama componentes](https://github.com/user-attachments/assets/8417f9d1-ca1b-403c-97fb-f7c5441b56f4)

## 2.3. Data Model
![aiplugin_9cb23b4a-93d0-493f-9ddb-3fd53f7907ac](https://github.com/user-attachments/assets/14f6c093-20a9-4e0e-bba1-b2ab7796ad56)

****

# 3. Usability analysis.

| Comment / Observation | Possible Improvement Action | Improvement Implementation (Yes / No) |
|------------------------|------------------------------|---------------------------------------|
| Mixed languages in the interface (e.g., “Sistema Operativo” vs. “Date of Birth”). | Standardize the UI language according to the target market or metric. | Yes |
| Preset buttons (Flat, Bass Boost, etc.) are too close together and lack context. | Visually separate each preset and add tooltips with brief descriptions. | Yes |
| In Statistics, the "Volume Over Time" chart axes show raw and overlapping timestamps. | Format the date/time and rotate X-axis labels for better readability. | No |
| The “Hearing Health Tips” list is very long and uniform, reducing the impact of critical recommendations. | Highlight critical recommendations (in red) and allow filtering or collapsing the list. | No |
| The “Risk Notifications” summary shows a number without explaining when or why it increases. | Add a tooltip or link: “What are risk notifications?” with details. | No |
| The app requests continuous microphone access (“Activate Microphone”) without clearly informing how audio data is stored or protected. | Include a privacy/consent notice before requesting permissions, detailing usage, storage, and revocation options. | No |
| In the “Features” section, icons and text have low contrast against the dark background, making them hard to read. | Increase contrast (brighter colors or lighter background) and add a hover state to enhance readability. | No |
****
# 4. Repository.

[WaveHeaven Repository.](https://github.com/AGR-23/WaveHeaven)

# 5. Video.
[WaveHeaven - Sprint #4 Video](https://www.youtube.com/watch?v=B9pXnRJlvI8)
### Note: Due to problems with the video editor, Alejandro's voice is heard too low. We apologize for the technical failure.

# 6. Project Management.

[WaveHeaven Wiki.](https://github.com/AGR-23/WaveHeaven/wiki)