# Prioritised requirements with the requirements specification template

### Requirement 1: Microphone access  
- **IF** the system is allowed to access the microphone, **THEN** the system **SHALL PROVIDE** the user **WITH THE ABILITY TO** enable or disable the microphone manually.  

- **Test:** Verify if the user can enable/disable microphone access from the system settings.  

### Requirement 2: Automatic volume adjustment  
- **WHEN** external noise levels increase, **THEN** the system **SHALL BE ABLE TO** adjust the volume automatically **TO** compensate for the change.  

- **Test:** Simulate an increase in background noise and verify that the system raises the volume proportionally.  

### Requirement 3: Profile (statistics)  
- **AFTER** completing each listening session, the system **SHALL PROVIDE** a summary of statistics **TO** the user, including listening time and average volume level.  

- **Test:** Verify that after every session, the system generates a statistics report.  

### Requirement 4: Manual categorized adaptation  
- **IF** the user changes the sound settings, **THEN** the system **SHALL PROVIDE** categories like "Music," "Podcasts," or "Calls" **TO** adapt the sound profile.  

- **Test:** Manually switch between sound categories and verify changes in adaptation.  

### Requirement 5: Hearing risk notifications  
- **IF** the user **IS** exposed **TO** high volume levels **FOR** more than 10 minutes, **THEN** the system **SHALL PROVIDE** hearing risk notifications **TO** alert the user **IF AND ONLY IF** the exposure exceeds 85 dB.  

- **Validation criteria:** Simulate audio exposure at 90 dB for 15 minutes and verify that the system generates a notification warning the user of hearing risks.  

### Requirement 6: Volume adjustment should be gradual  
- **IF** the volume is adjusted automatically, **THEN** the system **SHALL** ensure the volume changes are gradual **TO** avoid sudden transitions.  

- **Test:** Observe volume changes during automated adjustments to ensure smooth transitions.  

### Requirement 7: Generate reports on volume exposure  
- The system **SHALL PROVIDE** periodic reports **TO** the user, detailing how long they have been exposed to different volume levels.  

- **Test:** Generate and verify the accuracy of reports for various volume exposures.  

### Requirement 8: Balance control  
- The system **SHALL PROVIDE** a balance control **TO** adjust the audio output between the left and right channels.  

- **Test:** Verify that adjusting the balance slider correctly shifts the sound between the left and right speakers or headphones.  
 
### Requirement 9: Periodic hearing test  
- The system **SHALL PROVIDE** the user **WITH THE ABILITY TO** conduct periodic hearing tests and adjust sound settings accordingly.  

- **Test:** Verify that hearing tests can be completed and sound adjustments occur as recommended.  

### Requirement 10: Support for wired and wireless headphones  
- The system **SHALL BE ABLE TO** support both wired and wireless headphones without requiring manual switching between modes.  

- **Test:** Connect both types of headphones and ensure seamless functionality.  

### Requirement 11: Equalizer  
- The system **SHALL PROVIDE** an equalizer **WITH THE ABILITY TO** adjust frequencies manually for custom sound profiles.  

- **Test:** Test the manual adjustment of frequencies and verify the effects on sound.  

### Requirement 12: APIs  
- **IF** external applications need to integrate, **THEN** the system **SHALL PROVIDE** APIs **TO** allow interaction with its features.  

- **Test:** Verify the proper functioning of APIs with third-party apps.  

### Requirement 13: Browser extension  
- **WHEN** users access audio content through a browser, the system **SHALL PROVIDE** a browser extension **TO** enhance the audio experience directly from the browser.  

- **Test:** Install the browser extension and check its functionality during audio playback.  

### Requirement 14: Display statistics, tips, and recommendations  
- **AFTER** each session, the system **SHALL PROVIDE** personalized statistics and hearing health tips **TO** the user.  

- **Test:** Check if the system provides recommendations based on recent listening behavior.  

### Requirement 15: Sleep mode  
- **IF** the system is inactive for a certain period, **THEN** the system **SHALL BE ABLE TO** enter a low-power sleep mode automatically.  

- **Test:** Allow the system to remain idle and verify that sleep mode activates after a set time.  

### Requirement 16: Party mode  
- **WHEN** multiple users are listening together, the system **SHALL PROVIDE** a "Party Mode" **TO** optimize the audio settings for group listening.  

- **Test:** Activate Party Mode and verify enhanced audio distribution.  

### Requirement 17: Compatibility with external sound systems  
- The system **SHALL BE ABLE TO** connect and synchronize audio **WITH** external sound systems like smart speakers.  

- **Test:** Pair the system with smart speakers and ensure synchronized sound.  

### Requirement 18: Multi-device synchronization  
- **IF** the user has multiple devices, **THEN** the system **SHALL PROVIDE** the ability to synchronize audio across those devices.  

- **Test:** Test playback across multiple devices to ensure proper synchronization.  

### Requirement 19: Custom sound profiles  
- The system **SHALL PROVIDE** the user **WITH THE ABILITY TO** create and save custom sound profiles for different listening environments.  

- **Test:** Create custom sound profiles and verify that they can be applied to different scenarios.  

### Requirement 20: Volume normalization  
- **WHEN** there is a sudden spike in the audio input, the system **SHALL BE ABLE TO** automatically normalize the volume to a safe level.  

- **Test:** Simulate an unexpected volume increase and confirm that the system normalizes it immediately.