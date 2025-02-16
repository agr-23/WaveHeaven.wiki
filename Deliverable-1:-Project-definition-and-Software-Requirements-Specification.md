# **1. Introduction**

## 1.1  Purpose
The purpose of the WaveHeaven project is to address the growing concern of noise-induced hearing loss caused by prolonged headphone usage in noisy environments. This issue often arises when users increase the volume of their audio devices to compensate for ambient noise, unknowingly exposing themselves to harmful sound levels. WaveHeaven was developed to provide a solution by dynamically adjusting music volume based on real-time environmental noise levels. The project aims to mitigate the risk of irreversible hearing damage, promote auditory health, and enhance the overall listening experience. WaveHeaven is designed to assist individuals who frequently use headphones in changing environments, such as commuters, students, office workers, and music enthusiasts, by offering an automated, adaptive, and user-friendly solution that prioritizes both safety and convenience.

## 1.2 Scope
### a) Product Name:
WaveHeaven – A smart mobile application that automatically adjusts music volume based on ambient noise levels to protect users' hearing health.
WaveHeaven will offer the following functionalities:

### b) Product Features:

WaveHeaven will provide users with an intelligent and adaptive audio experience by offering the following key features:
- Real-time ambient noise analysis using the device’s microphone.

- Automatic music volume adjustment to ensure an optimal listening experience without manual intervention.

- Integration with popular music platforms for seamless audio control.

- Adaptive settings for different environments, allowing the app to learn and optimize volume preferences over time.

- Volume increase in quiet environments to maintain a balanced experience.

- User-friendly interface for quick access to volume settings and feedback.

- Safety notifications to alert users when noise levels reach thresholds that could damage hearing.

### c) Software Application:
WaveHeaven is designed for individuals who frequently listen to music in noisy environments, such as public transportation, gyms, or workplaces. It caters to:

- Young people and adults who are regular music listeners.

- People using headphones in high-noise environments and looking for an automated solution.

- Users with sensitive hearing who require precise volume adjustments to prevent discomfort or damage.

#### Benefits:

- Prevents hearing damage by maintaining safe volume levels.
- Eliminates the need for manual adjustments, providing a seamless listening experience.
- Ensures sound clarity in different noise conditions.
- Improves quality of life through innovative audio management.

#### Objectives and Goals:

- Provide an intelligent and effortless volume adjustment system.
- Ensure user safety by reducing exposure to harmful noise levels.
- Position WaveHeaven as a pioneering technology in the music and wellness market.
- Attract partnerships with music streaming services and hearing aid manufacturers.

### d) Consistency with Higher-Level Specifications:
The scope of WaveHeaven aligns with the team’s vision of protecting hearing health while improving the music experience. The decision to develop a web application ensures broader accessibility without requiring mobile installation. The product is designed to meet the needs of users who seek an adaptive, seamless, and intuitive way to manage their music volume based on their environment, reinforcing its value in entertainment and health-conscious markets.

## 1.3 Product Overview
### 1.3.1 Product perspective
WaveHeaven is an innovative, web-based platform designed to protect users' hearing by automatically adjusting music volume in response to ambient noise levels. The system will be developed using Django, which will handle the core server-side logic, manage the processing of audio preferences, and facilitate communication with the MySQL database where user profiles and noise levels will be stored. Bootstrap will be used to ensure the platform is responsive and user-friendly across various devices and screen sizes, creating a clean, intuitive interface that prioritizes the user experience.

The backend will rely on Python to process ambient noise data and adjust audio settings accordingly in real time. OpenAI's GPT-3.5 API will be integrated to offer personalized, AI-generated suggestions for users, such as adjusting their music preferences based on their listening history and noise environment. MySQL will store essential data, such as user settings, environmental noise levels, and usage patterns, allowing for consistent, personalized interactions.

To facilitate smooth collaboration and version tracking, GitHub will be used as the version control system, ensuring that the development process remains transparent and organized. The most crucial interaction within the system will occur between Django and MySQL, with Django orchestrating user requests and interfacing with the database to ensure dynamic and responsive interactions.

WaveHeaven’s design will be adaptable, ensuring compatibility with mobile devices and desktop environments. It will also provide real-time, seamless updates for users who want a hands-free, noise-aware music experience. This platform aims to combine cutting-edge technology with simple usability to enhance users' health and enjoyment.

### 1.3.2 Product functions
WaveHeaven is designed to provide a seamless and adaptive music experience by adjusting the volume of the audio based on the surrounding noise levels. Its main functions include:

- Real-time volume adjustment: The application automatically adjusts the music volume based on the ambient noise detected through the device’s microphone, ensuring that the user’s hearing is protected while maintaining a consistent and enjoyable listening experience.

- Music platform integration: WaveHeaven integrates with popular music streaming platforms, allowing users to enjoy a fully customized experience without having to manually adjust the volume.

- Noise level detection and analysis: The app continuously analyzes the ambient noise level in the user’s environment, using the device’s microphone to make dynamic adjustments to the audio output in real-time.

- User interface for settings and feedback: A user-friendly interface allows users to customize their experience, adjusting the sensitivity of noise detection and volume control, and provides instant feedback on noise levels with notifications when they exceed safe thresholds.

- Personalized audio adjustments: Over time, the app learns from the user’s environment and preferences, offering personalized volume adjustment profiles for different settings (e.g., public transport, gym, home).

- Environmental adaptation: The app automatically increases the volume when ambient noise is low, ensuring users enjoy their music without compromising hearing safety.

- Notifications and alerts: Users receive notifications when noise levels reach unsafe thresholds, promoting hearing health and preventing excessive exposure to loud sounds.

- Device compatibility: WaveHeaven works across a variety of devices with microphones, ensuring that users can use the platform on smartphones, laptops, or tablets.

- Feedback mechanism: The system allows users to provide feedback about the music experience and volume adjustments, helping to fine-tune the app’s functionality over time.
### 1.3.3 User characteristics

The target audience for WaveHeaven includes individuals of various ages who are concerned with protecting their hearing while enjoying music in noisy environments. The application is designed to be accessible to a wide range of users, including young adults and adults, with a particular focus on:

**Age Range:** Primarily young adults and adults, aged 18 and above, who frequently listen to music, especially in environments where background noise is common, such as public transport, gyms, and workplaces.

**Technological Familiarity:** Users are expected to have a basic understanding of how to use web applications, including familiarity with navigating websites and interacting with audio settings. While the web will be intuitive and user-friendly, some basic technological knowledge, such as volume control and notification management, is required.

**Hearing Sensitivity:** The app is designed for individuals who are conscious of their hearing health. This includes people with sensitive hearing who may be more susceptible to noise-induced hearing damage, as well as those who want to maintain their hearing health by avoiding prolonged exposure to loud music.

**No Special Disabilities:** The app does not specifically cater to individuals with disabilities, but its accessibility features, such as clear notifications and a straightforward interface, make it usable for a broad audience, including people with mild impairments. The platform will focus on user-friendly design to minimize barriers.

**Music Enthusiasts:** Users will be those who value an optimal music experience and are likely to be using headphones or earphones in noisy environments. They are generally open to adopting new technology to enhance their music listening experience without compromising their hearing.

**Openness to Personalized Features:** Users should be open to having their music volume adjusted automatically based on the environment, trusting the app's algorithms to manage the balance between sound clarity and hearing protection.

### 1.3.4 Limitations

**a) Regulatory Policies:**
WaveHeaven must comply with local regulations related to data protection, particularly the Ley 1581 de 2012 on the protection of personal data. This law establishes principles for data processing, the rights of users, and the obligations of entities that handle personal data. WaveHeaven must ensure that user data is processed securely, with clear privacy policies, and provide users with the right to access, update, and delete their personal information in accordance with Colombian regulations.

**b) Hardware Limitations:**
The platform will be web-based, meaning that users' devices (smartphones, tablets, and computers) need to meet the minimum hardware specifications to run the application smoothly. The app will rely on device microphones to detect environmental noise, so the quality of the microphone may impact its performance, particularly on lower-end devices.

**c) Interfaces with Other Applications:**
The integration of third-party services like OpenAI’s GPT-3 for personalized recommendations, or syncing volume preferences with external apps (such as music platforms), will require the development of proper interfaces. The integration must be seamless, respecting external API limitations and data standards.

**d) Parallel Operation:**
The application must be capable of adjusting to fluctuating noise levels in real-time, while running concurrently with other apps like music players or streaming services. The software must ensure that changes in the volume or sound profile do not interfere with other audio apps running on the user’s device.

**e) Audit Functions:**
WaveHeaven will include basic audit functionalities to track users' interactions with the app. These records will be important for understanding user preferences and improving the algorithm, but they must be handled securely to protect user privacy.

**f) Control Functions:**
Control functions will focus on managing user settings (e.g., sensitivity to noise, preferred volume levels). These functions must be simple and easy to access, allowing users to customize their experience based on their hearing protection needs.

**g) Signal Handshake Protocols:**
Communication between the app and external systems (such as music services or sound detection APIs) will need to use secure and efficient handshake protocols. The app should implement measures like token-based authentication and encrypted data transmission to ensure secure interactions.

**h) Quality Requirements:**
Reliability: The app should maintain a high level of reliability, with minimal downtime, to ensure a seamless user experience.
Response Time: The volume adjustments must occur in real-time, ensuring users experience no delay or lag in the audio response when noise levels change.
Data Security: All data (including audio levels, user preferences, and usage statistics) must be encrypted and stored securely to prevent unauthorized access.

**i) Criticality of the Application:**
While WaveHeaven is not a critical service, it plays a key role in preserving users' hearing health and enhancing their music experience. A malfunction in the app’s noise-detection algorithm could result in discomfort or reduced effectiveness, but it won’t endanger user safety.

**j) Safety and Security Considerations:**
The application will implement robust security measures to protect user data, especially considering the sensitive nature of personal health-related information. The system will also include mechanisms to prevent misuse of personal data, especially in the context of health monitoring.

**k) Physical/Mental Considerations:**
The app will be designed to be accessible, considering users with varying levels of technological expertise and potential auditory impairments. The user interface will be simple and clear, with features like text size adjustments and color contrast to accommodate users with visual or cognitive challenges.

## 1.4 Definitions
| **Term**                        | **Definition**                                                                                                                                                             |
|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **WaveHeaven**                   | A web application designed to adjust the volume of music based on the surrounding noise, helping users protect their hearing health by controlling audio levels.               |
| **Personal Data**                | Any information that relates to an identified or identifiable individual, such as names, email addresses, and preferences.                                                   |
| **API**              |Application Programming Interface, a set of tools and protocols that allow applications to communicate with each other.                           |
| **Django**                    | A high-level Python web framework that allows rapid development of web applications.        |
| **Microphone API**             | An application programming interface used to access and control a device's microphone to detect environmental sounds. |
| **MVP**                | Minimum Viable Product, a version of a product that includes only the essential features needed to satisfy early users.                                |
| **UI** | User Interface, the space where interactions between users and machines occur.                                |
| **UX**              | User Experience, the perceptions and responses of a user resulting from the use of a product, system, or service.                                                                 |
| **OpenAI API**             | A set of tools provided by OpenAI for integrating artificial intelligence into third-party applications.                                                    |
| **Data Processing Agreement**    | A contract between parties that defines how personal data will be processed, ensuring compliance with data protection laws like Ley 1581 in Colombia or GDPR for international users. |
| **Hearing Protection**           | A key feature of WaveHeaven, ensuring that users' music volumes are adjusted to safe levels based on environmental noise, protecting their hearing health.                      |
| **MySQL**          |MySQL is an open-source relational database system used in WaveHeaven to store user data, audio preferences, environmental noise data, and usage history. It ensures fast querying and scalability.          |
| **Bootstrap**                      | Bootstrap is a front-end framework that facilitates the design of responsive web interfaces. It ensures WaveHeaven is mobile-friendly and adapts to various screen sizes, providing an intuitive user experience                 |
| **Noise Detection**              | The process of capturing and analyzing ambient noise levels using the device's microphone, which is central to WaveHeaven's functionality.                                    |
| **GitHub**       | GitHub is a version control system used to manage and track changes in the source code. In WaveHeaven, it ensures smooth collaboration among the development team, maintaining transparency and orderly code management.          |

# **2 References**

## a) Sample input/output formats:

### Input Formats

Ambient noise levels captured by the device’s microphone (measured in decibels, dB).

User preferences (e.g., volume thresholds, sensitivity settings).

Real-time audio stream from music platforms (e.g., Spotify, Apple Music).

**Microphone Input:**
Raw audio data from the user’s microphone (via MediaDevices.getUserMedia()).

Sample rate: 44.1 kHz or 48 kHz.

Format: PCM (Pulse Code Modulation).

**External Noise Data:**
Decibel levels calculated from the microphone input.
Example: `"noiseLevel": 65 // Range: 0-100`

### Output Formats

Adjusted audio volume sent to headphones or speakers.

Notifications to the user (e.g., “Ambient noise level high. Volume increased to 75%”).

Logs of noise levels and volume adjustments for user review.

**Volume Adjustment:**
Adjusted volume level sent to the user’s headphones.
Example: `"adjustedVolume": 75 // Range: 0-100`

**API Responses:**
YouTube/Spotify API responses for playback control.
Example:
`{`
  `"status": "success",`
  `"action": "play",`
  `"track": "Song Name",`
  `"volume": 80`
`}`

### Cost Analysis:
- API usage costs (YouTube, Spotify): Variable based on usage.
- Hosting Costs.

## b) Supporting or Background Information:

**Problem Statement:**
Prolonged exposure to high volume levels, especially in noisy environments, can lead to irreversible hearing damage. Many users are unaware of the risks and manually increase volume levels to compensate for ambient noise. WaveHeaven addresses this issue by automating volume adjustments to maintain safe listening levels.

**Research and Studies:**

WHO Guidelines: Exposure to noise levels above 85 dB for extended periods can cause hearing loss.
World Health Organization. Deafness and hearing loss: Safe listening. Retrieved February 7, 2025, from https://www.who.int/news-room/questions-and-answers/item/deafness-and-hearing-loss-safe-listening
World Health Organization. (2015). Hearing loss due to recreational exposure to loud sounds: A review. World Health Organization. Retrieved from https://iris.who.int/bitstream/handle/10665/154589/9789241508513_eng.pdf

CDC Reports: 1 in 4 adults in the U.S. shows signs of noise-induced hearing loss due to unsafe listening practices.
National Institute on Deafness and Other Communication Disorders. (n.d.). CDC report shows adults have signs of noise-induced hearing loss. Noisy Planet. Retrieved from https://www.noisyplanet.nidcd.nih.gov/have-you-heard/CDC-report-shows-adults-have-signs-of-noise-induced-hearing-loss

User Surveys: Preliminary surveys indicate that 70% of headphone users increase volume in noisy environments, and 80% are unaware of safe listening thresholds.
World Health Organization. (2021). Make listening safe: Brochure. World Health Organization. Retrieved from https://cdn.who.int/media/docs/default-source/documents/health-topics/deafness-and-hearing-loss/mls-brochure-english-2021.pdf?sfvrsn=bf19b448_5

## c) Description of Problems to Be Solved

WaveHeaven aims to solve the following problems:

**Hearing Health Risks:** Prevents noise-induced hearing loss by ensuring users do not exceed safe volume levels.

**Manual Adjustments:** Eliminates the need for users to constantly adjust volume in changing environments.

**Awareness Gap:** Educates users about safe listening practices through notifications and feedback.

**Inconsistent Audio Experience:** Provides a seamless and adaptive audio experience across various environments.

## d) Special Packaging Instructions
**Export Compliance:**
The website will comply with national data privacy regulations and will not collect or store sensitive data without the user's explicit consent.

The use of technologies or libraries restricted by export laws will be avoided.

**Security Requirements:**
- Encrypt sensitive data (e.g., OAuth tokens, user credentials) using AES-256.
Use HTTPS for all API communications.
- Implement secure authentication (e.g., JWT with expiration).
**Initial Loading:**
- Include a loading screen while the app connects to YouTube/Spotify APIs.
User data (e.g., preferences, adjustment history) will be stored locally in the browser (localStorage or secure cookies) to minimize security risks.

**Export and Distribution:**
Although WaveHeaven is initially developed for a national audience, the packaging process must consider future international distribution. All packaging will adhere to applicable export regulations.

**Deployment and Updates:**
Users will always have access to the latest version of the website without the need for manual downloads or installations.
****

# **3. Specific requirements**

## 3.1 External Interfaces

### EI01: Audio Input Interface
- **Name of item:** Audio Input Interface  
- **Description of purpose:** Allows users to capture audio from microphones or external sources.  
- **Source of input:** User's microphone or external audio devices.  
- **Valid range, accuracy, and/or tolerance:** 44.1 kHz - 192 kHz sample rate, 16-bit - 32-bit depth.  
- **Units of measure:** kHz (sample rate), bit depth.  
- **Timing:** Real-time processing.  
- **Relationships to other inputs/outputs:** Directly affects audio processing and enhancement.  
- **Screen formats/organization:** N/A  
- **Window formats/organization:** N/A  
- **Data formats:** WAV, MP3, FLAC, AAC.  
- **Command formats:** API calls or GUI selection.  
- **End messages:** Confirmation of input detection.  

### EI02: Audio Output Interface
- **Name of item:** Audio Output Interface  
- **Description of purpose:** Delivers enhanced audio to the user’s output device.  
- **Destination of output:** Speakers, headphones, external audio devices.  
- **Valid range, accuracy, and/or tolerance:** 44.1 kHz - 192 kHz sample rate, 16-bit - 32-bit depth.  
- **Units of measure:** kHz, bit depth.  
- **Timing:** Real-time processing.  
- **Relationships to other inputs/outputs:** Dependent on input interface and processing module.  
- **Screen formats/organization:** N/A  
- **Window formats/organization:** N/A  
- **Data formats:** WAV, MP3, FLAC, AAC.  
- **Command formats:** API calls or GUI selection.  
- **End messages:** Confirmation of audio playback.  

## 3.2 Functions

### Functional Requirements

- **FR01: Audio Enhancement**  
  *The system SHALL provide real-time audio enhancement by reducing noise and improving clarity.*  

- **FR02: Equalizer Adjustment**  
  *The system SHALL allow users to adjust audio frequencies through a customizable equalizer.*  

- **FR03: Volume Normalization**  
  *The system SHALL normalize volume levels to prevent abrupt changes.*  

- **FR04: Sound Profiles**  
  *The system SHALL offer predefined and user-configurable sound profiles.*  

- **FR05: Hearing Test Integration**  
  *The system SHALL include a periodic hearing test to tailor sound optimization.*  

- **FR06: Dynamic Range Compression**  
  *The system SHALL apply dynamic range compression for better clarity at low volumes.*  

- **FR07: Custom Audio Effects**  
  *The system SHALL allow users to apply custom audio effects, such as reverb and echo.*  

- **FR08: Multi-Channel Audio Routing**  
  *The system SHALL support dynamic routing of multiple audio channels for flexible processing.*  

- **FR09: Background Noise Cancellation**  
  *The system SHALL offer background noise cancellation for improved speech clarity.*  

- **FR10: 3D Spatial Audio**  
  *The system SHALL simulate 3D spatial audio for immersive experiences.*  

- **FR11: Bluetooth Device Support**  
  *The system SHALL be compatible with Bluetooth audio devices.*  

- **FR12: Audio Clip Export**  
  *The system SHALL allow users to export audio clips in various formats for later use.*  

- **FR13: Browser Extension**  
  *The system SHALL provide a browser extension for enhancing web-based audio.*  

- **FR14: Automatic Gain Control**  
  *The system SHALL automatically adjust gain based on ambient noise levels.*  

- **FR15: User Profiles**  
  *The system SHALL support multiple user profiles with distinct audio preferences.*  

- **FR16: Audio Format Conversion**  
  *The system SHALL support conversion between common audio formats.*  

- **FR17: Report Generation**  
  *The system SHALL generate reports on volume exposure and audio settings usage.*  

- **FR18: Accessibility Features**  
  *The system SHALL provide accessibility options, including subtitles and text-to-speech.*  

- **FR19: Local and Cloud Backup**  
  *The system SHALL allow users to back up and restore audio settings locally and in the cloud.*  

- **FR20: Custom Alerts**  
  *The system SHALL provide custom alerts for hearing safety warnings.*  

## 3.3 Usability Requirements

- **UR01: Intuitive Interface**  
  *The system SHALL have a user-friendly interface that requires minimal learning effort.*  

- **UR02: Multi-Language Support**  
  *The system SHALL support at least five different languages.*  

- **UR03: Customizable UI**  
  *The system SHALL allow users to customize the interface layout and themes.*  

- **UR04: One-Tap Presets**  
  *The system SHALL provide one-tap audio preset selection.*  

- **UR05: Adaptive Accessibility Features**  
  *The system SHALL provide adaptive accessibility options, including customizable shortcuts and assistive input methods.*  

## 3.4 Performance Requirements

- **PR01: Real-Time Processing**  
  *The system SHALL process audio with a latency of less than 20 ms.*  

- **PR02: Multi-User Access**  
  *The system SHALL allow multiple users to access the system simultaneously without performance degradation.*  

- **PR03: Profile Storage Capacity**  
  *The system SHALL support storing at least 100 user-configurable audio profiles.*  

- **PR04: CPU Usage**  
  *The system SHALL consume no more than 10% of CPU resources in standard operation.*  

- **PR05: Network Bandwidth**  
  *The system SHALL operate with a bandwidth consumption of less than 100 kbps in cloud mode.*  

## 3.5 Logical Database Requirements

- **LDR01: User Preferences**  
  *The system SHALL store user audio preferences persistently.*  

- **LDR02: Hearing Test Data**  
  *The system SHALL store historical hearing test results for analysis.*  

- **LDR03: Audio Profile Management**  
  *The system SHALL allow users to create, update, and delete audio profiles.*  

- **LDR04: Usage Logs**  
  *The system SHALL log audio enhancement usage and volume levels.*  

- **LDR05: Cloud Synchronization**  
  *The system SHALL synchronize user settings with cloud storage.*  

## 3.6 Design Constraints

### **DC01: Compliance with Audio Standards**  
*The system SHALL comply with IEEE 269 and ITU-T P.862 standards.*  

### **DC02: Browser Compatibility**  
*The system SHALL be compatible with major web browsers, including Chrome, Firefox, Edge, and Safari.*  

### **DC03: Responsive Design**  
*The system SHALL be optimized for both desktop and mobile web experiences, ensuring usability on various screen sizes.*  

### **DC04: Basic Data Protection**  
*The system SHALL implement HTTPS encryption for all transmitted user data and store sensitive information securely.*  

### **DC05: Open API Standard**  
*The system SHALL provide an open API for third-party integrations.* 
**** 

# **4. Video**
[WaveHeaven - Video](https://youtu.be/DB3Xbjkd4rw)
****

# **5. Project management**
[Github Repository](https://github.com/AGR-23/WaveHeaven/wiki)