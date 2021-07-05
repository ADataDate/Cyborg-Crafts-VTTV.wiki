# Cyborg Crafts: Vibrotactile Tongue Vision (VTTV)
[![VTTV video](https://github.com/ADataDate/Cyborg-Crafts-VTTV/blob/main/images/ccplaybutton.png)](https://youtu.be/UD9IrikeVV8)


### Team
**Cyborg Crafts** is a collaboration between five researchers at the University of Colorado, Boulder.

(advisor) Daniel Leithinger, assistant professor (ATLAS Institute & Computer Science) creates shape-changing human-computer interfaces that push digital information past the boundaries of flat displays, and into the real world. Motivated by the belief that computers must embrace the dexterity and expressiveness of the human body, his interfaces allow users to touch, grasp and deform data physically. Daniel received his Ph.D. at the MIT Media Lab in 2015. His academic publications have been published at ACM UIST, TEI, and CHI conferences, and he has received design awards from Fast Company, Red Dot, and IDEA. Projects like "inFORM" have been exhibited at the Cooper Hewitt Design Museum, Ars Electronica Museum, and the Milan Design Week. For more information about Daniel Leithinger's past work with the Tangible Media Group at the MIT Media lab, visit his MIT Media Lab page.

**Sandra Bae** leans towards things at the intersection of computation and design. She likes to work on projects as a developer and designer with a focus on information visualization and has worked with NASA-JPL, the John Muir Institute, and the Exploratorium Museum. She is interested in how interactive visualizations can help break down complex topics and promote creativity, storytelling, and insight. Broadly speaking, she is interested in projects that promote the interplay of human, machine, and data. Sandra is co-advised by Danielle Szafir and Ellen Do, and she is a member of both the VisuaLab and ACME Lab. She holds a BA in human-computer interactions and an MS in computer science, both from the University of California, Davis. Website: https://sandrabae.github.io/

**Chris Hill** is a Ph.D. student in Creative Technology and Design advised by Ann Eisenberg and Daniel Leithinger. He is a McNair Scholar, a Google CS Research Mentorship participant, and he received honorable mention in the 2020 Computing Research Association Outstanding Undergraduate Researcher awards. His research interests lie in human augmentation, sensory extension, transhumanism, biohacking, and educational technology. These interests have led to the development of open-source sensory extension and augmentation devices that he hopes will be replicated, accelerating scientific discovery and building stronger development communities in the field. Website https://chrisnhill.com/


**Casey Hunt** is an ACS Certified Biochemist with a Bachelor’s degree from the University of Utah. After several years of work in environmental and personnel monitoring for the immuno-oncology startup NextCure, Casey became fascinated by the myriad of sensors in the lab designed to track personnel (and microbe) activity—as well as the psychosocial factors at play in this ubiquitous sensing environment. For the last two years, she has designed novel sensing techniques for ubiquitous computing applications as a Master’s student in Creative Technology and Design and a member of the THING Lab at the CU ATLAS Institute. Casey is especially motivated by the need for haptic systems to facilitate remote collaboration and connection. Personal Website: https://caseyhunt.github.io/

**Netta Ofer** is a Research Master's student in the Living Matter Lab at the ATLAS Institute. Her background is in media studies, human-computer interaction (HCI), and interaction design from the Media Innovation Lab (milab) at IDC Herzliya. Netta's work has focused on how coding can create creative and personally-meaningful opportunities for children, specifically by bridging the digital and physical worlds. Today, her design research aims to discuss the relationship between the designed and natural world, and the human body from a speculative and critical lens. 


**Mary Etta West** completed her Bachelor of Science in Electrical Engineering from the University of Nevada Las Vegas in 2015. She went on to spend five years in the industry inventing and designing products and tools for SparkFun Electronics and Boulder Engineering Studio. She is currently in her second year as a Ph.D. student in Computer Science at the University of Colorado Boulder focusing on wearables, human-computer interaction and integration, physical computing, robotics, and data physicalization. She is advised by Danielle Szafir, Ben Shapiro, and Joel Swanson. Personal website: www.ettawest.com 
  

*All authors contributed equally to this project 

***
![Development Roadmap](https://github.com/ADataDate/Cyborg-Crafts-VTTV/blob/main/images/Development%20Roadmap.png)
***



### Pitch 

Cyborg Crafts: Vibrotactile Tongue Vision (VTTV) is a seven-segment vibrotactile tongue display that enables users to augment auditory and visual experiences through haptics. 

### Description

The Vibrotactile Tongue Vision (VTTV) system is an open-source programmable tongue display unit (TDU) that augments visual and auditory experiences through haptic feedback. VTTV is designed to be low floor and wide walls [1], enabling those without embedded systems skills to fabricate a TDU, controller, and craft tactile experiences easily. Experienced engineers, researchers, makers, and artists can hack VTTV to be an actuator in their projects. Cyborg Crafts will design, fabricate, and implement a TDU that will extend the user’s perception through a vibrotactile display. The project will also produce a controller to program haptic patterns directly to the VTTV system. 
TDUs typically use electrotactile stimulation to display information to the user. These systems produce sensations by generating voltage pulses from electrodes to the user’s tongue. These commercial TDU systems are closed source, prohibitively expensive, and compromise haptic resolution for user comfort. Cyborg Crafts proposes an alternative to electrotactile TDUs, a novel system that uses ERM motors for actuation. 
Cyborg Craft’s goal is to enable anyone to fabricate their own TDU using easily accessible materials with affordable tools. The merit of this project will be to produce a replicable design with instructions on free-to-use online platforms such as Instructables. This will enable makers, students, artists, hackers, and researchers to fabricate and implement a TDU that will interface with projects as an output device. Through the Student Innovation Challenge, we will be able to present a new type of tongue display that uses vibrotactile outputs to the IEEE research community.

### Introduction
Crafting is the act of skillfully creating an object or an experience such as a story or narrative [2]. There is a tradition of sharing crafted sensory experiences, from the sharing of a mixtape/playlist; to sharing photos from a vacation. These experiences are often passive and static; one cannot feel the explosions of fireworks in a photo or feel the crashing of tidal waves in a video. Vibrotactile Tongue Vision (VTTV) prioritizes the crafting of tactile actuation that can be connected to other sensory experiences. Similar to associating scents with specific experiences [4], one can create a tactile experience that will be associated with static experiences. Through the creation and dissemination of VTTV, we will introduce a new genre of human augmentation: sensory crafting. Sensory crafting is the crafting of a sensory experience to be shared from one human's sensory modality (e.g., visual, auditory) to another through a mediating device. Unlike previous devices where the user reacts to transduced signals from sensors, VTTV encourages users to reflect on their own sensory experiences and then program actuation to be shared. In addition to a sensory crafting device, VTTV is also an open-source, hackable tongue display unit (TDU) that can be utilized as a haptic output for various research and maker applications.

We have split our research questions into development and testing research questions:

_DQ: How might we empower non-engineer users to build, program, and share haptic experiences by using easily accessible materials and tools?_

_TQ: What sensory experiences do users recreate with a low-floor, wide-walls vibrotactile TDU, and how do they form relationships between experiences and vibration intensity and pattern?_

### Motivation
VTTV is motivated by our interest in enabling users to craft tactile sensory experiences. Crafting tactile experiences has the potential to engage a wide range of users through an accessible interface and hackable TDU actuator. The tongue is an extremely sensitive and uniquely discrete area for open-source haptic output that has not been fully explored [3].
 
### VTTV
The VTTV will use seven ERM coin cell vibration motors (Figure 1). The TDU will be interfaced with a controller and be encased in an easily sourceable, mouth-safe, substrate. The controller will programmatically control seven individual haptic motors using a Raspberry Pi 4, syntacts board, Texas Instruments’ DRV2605L haptic motor drivers, an LCD screen, and potentiometers. 

![TDU](https://github.com/ADataDate/Cyborg-Crafts-VTTV/blob/main/images/TDU.PNG)

![Controller](https://github.com/ADataDate/Cyborg-Crafts-VTTV/blob/main/images/controller.PNG)

### Motivating Scenarios
Target users are makers, artists, and HCI researchers. To better illustrate this proposal’s motivation we present the following scenarios. For each scenario, the user found the VTTV through its open-source documentation; has crafted a VTTV; and has an understanding of how to control the VTTV system.

Walking along the shoreline during sunset, Cypress observes the push and pull of the waves and the soft ripples on the shore. This is an experience they want to augment with haptics and share. They insert the TDU in their mouth and begin synthesizing haptic expressions of the visual experience in real-time utilizing the analog mode of the controller. Cypress programs the sunset first focusing on the vibration motor number one, furthest back on the tongue. For 30 seconds the intensity of the vibration slowly fades from a PWM signal of 200 (78% duty cycle) down to 0. To simulate the waves and soft ripples moving to shore they program timed “rolls” with decreasing intensity on the bottom four motors.  


Nikita is working on choreographing her own haptic performances. After adding her music files to the VTTV controller, Nikita connects her VTTV to the controller. As the first song starts to play, she shifts her focus to the sensations on her tongue. Adjusting the haptic experience as she paces through her choreography, Nikita creates a tactile world for the audience to experience alongside the audio and visual performance of the piece. Happy with the way the finished work adds to the music and performance, she saves the programmed actuation to removable storage on the VTTV controller, uploads the pattern online, and shares it with a community of dancers that use VTTV. 
Development Roadmap
We will produce one controller for the final submission. We have identified the major software components as the GUI, haptic effects library, sequencer, and systems integration and test. We will produce a full prototype along with documentation by the June 18th deadline. 
Commitment to Open Source Design
Building an open-source, accessible system is central to the vision of Cyborg Crafts. In addition to the challenge requirements, we will release detailed instructions on sites like Instructables, Hackster, and Make:Projects. If accepted, Cyborg Crafts will also release our proposal as open-source for future engineers and makers who are looking for experimental TDU systems, or for students who are looking for examples of accepted student challenge proposals.

### References
1. Resnick, M., Myers, B., Nakakoji, K., Shneiderman, B., Pausch, R., Selker, T., & Eisenberg, M. 2005. Design principles for tools to support creative thinking. In NSF Workshop Report on Creativity Support Tools. 25–35. 
2. https://dictionary.cambridge.org/us/dictionary/english/crafting
3. Lozano, C. A., Kaczmarek, K. A., & Santello, M. (2009). Electrotactile stimulation on the tongue: Intensity perception, discrimination, and cross-modality estimation. Somatosensory & motor research, 26(2), 50–63. https://doi.org/10.1080/08990220903158797
Kaye, J. J. (2004). Making Scents: aromatic output for HCI. interactions, 11(1), 48-61.


### Commitment to Open Source Design
Building an open-source, accessible system is central to the vision of Cyborg Crafts. In addition to the challenge requirements, we will release detailed instructions on sites like Instructables, Hackster, and Make: Projects. If accepted, Cyborg Crafts will also release our proposal as open-source for future engineers and makers who are looking for experimental TDU systems, or for students who are looking for examples of accepted student challenge proposals.
