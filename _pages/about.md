---
permalink: /
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm Roy Yao, a senior at UC Berkeley pursuing a B.S. in Electrical Engineering & Computer Science and Bioengineering (May 2027). I'm interested in medical imaging, biomedical devices, and neurotechnology, especially projects that combine hardware, signal processing, and machine learning.

## Research

At Berkeley's [Conolly Lab](https://bisl.studentorg.berkeley.edu/) with [Professor Steven Conolly](https://www2.eecs.berkeley.edu/Faculty/Homepages/sconolly.html), I design and characterize a low-noise analog front end for magnetic particle imaging (MPI), from circuit simulation and PCB design to bench validation.

Previously, at [Chen Lab](https://pme.site.nthu.edu.tw/p/406-1308-74024,r4027.php?Lang=en) at [National Tsing Hua University](https://nthu-en.site.nthu.edu.tw/), I built Python/OpenCV pipelines to detect nanoparticle transit events in microfluidic channels and validate video-derived counts against lock-in measurements. At [Ganguly Lab](https://www.gangulylab.org/) at [UCSF](https://www.ucsf.edu/), I applied signal processing and neural-network models to brain-computer interface signals for action classification.

I also work on multimodal silent-speech decoding through [Neurotech@Berkeley](https://neurotech.studentorg.berkeley.edu/). 

## Industry Experience

At [Varex Imaging](https://www.vareximaging.com/), I developed Geant4 simulations and multi-material phantom workflows to evaluate charge-sharing correction for photon-counting CT detectors, demonstrating a 2× SNR improvement in simulation and measured data. I also co-authored a submission to [SPIE Medical Imaging 2027](https://spie.org/conferences-and-exhibitions/medical-imaging) and built tools to improve calibration and quantitative analysis.

At [Liferiver Biotech](https://www.liferiver.com.cn/) in Shanghai, I wrote PCR and RT-PCR kit manuals for global sales and learned about diagnostic workflows, technical documentation, testing standards, and regulatory processes.

## Leadership & Service

As Webmaster for the [Bioengineering Honor Society (BioEHS)](https://bioehs.studentorg.berkeley.edu/), I maintain the website and candidate portal, using Django for the backend and React/JavaScript for the frontend, and build resources for Bioengineering undergraduates.

As Co-Vice President of Berkeley's [Bioengineering Mentorship Program (BMP)](https://bioeng.berkeley.edu/bmp), I help lead student mentorship, outreach, and academic and professional programming. I also volunteer with [Tzu Chi](https://www.tzuchi.us/) through Oakland street cleanups and free tutoring.

## Projects

**[3D Room Reconstruction from Reflections](https://alone10124.github.io/cs180_final_project/) (CS 180)**<br>
We combined photos of a mirrored ornament into a 360° panorama, removed the photographer by blending views, and reconstructed the room with Pano2Room. On simulated rooms, my U-Net improved panorama PSNR from 17.7 to 23.6 dB. See my [other CS 180 projects](/cs180/) and the [course site](https://cal-cs180.github.io/fa26/).

**[Cyclic EPI for Quantitative MRI](files/ee290.pdf) (EE 290)**<br>
I helped develop a PyPulseq sequence that shifts the starting line in k-space between shots to reconstruct a full image at each echo time. In KomaMRI simulations, we eliminated geometric shifts of up to 17 voxels. We also scanned a head phantom on a GE 3 T MRI scanner.

**Vision-Guided Drone Delivery (EECS 106A)**<br>
I helped write and flight-test ROS 2 software that used GPS to approach the drop zone and a downward-facing camera to guide the PX4 autopilot during descent. Our drone landed autonomously within 30 cm of the target center.

**Robotics Manipulation & Mobile Navigation (EECS 106A)**<br>
I used RealSense point clouds and MoveIt to plan motions for a UR7e robotic arm. For TurtleBot 3, I built a ROS 2 mapping system that updates an occupancy grid from LiDAR measurements.

**[Microfluidic Single-Cell Dispensing Device](files/bioe121l.pdf) (BioE 121L)**<br>
I designed and tested a device that traps 40 µm beads as stand-ins for cells in a layout compatible with 96-well plates. With 80 µm channels, 13 of 16 traps captured a single bead (81.25%).

**[EMG-Based Word Detection Sensor](files/bioe101.pdf) (BioE 101)**<br>
I built a facial EMG sensor with two AD620 amplifiers and an Arduino MKR Zero. I tested several methods for recognizing words from muscle signals and achieved about 80% accuracy.

**[Silent Speech Decoding](files/ntab_poster.pdf) (Neurotech@Berkeley)**<br>
I analyzed the timing of audio, facial landmarks, video, and laser-speckle measurements. A CNN I trained on laser-speckle time series achieved 71.15% accuracy across 30 classes.

**Pintos Operating System ([CS 162](https://cs162.org/))**<br>
I implemented process management, system calls, thread synchronization, priority scheduling, and file system operations in Pintos. I used GDB to debug kernel and concurrency issues.

**[UC Berkeley Bioengineering Course Map](https://bioehs.studentorg.berkeley.edu/studentservices/coursemapinteractive/)**<br>
I created an interactive map of 45 undergraduate Bioengineering courses showing prerequisites, technical topics, concentrations, and student tips.

**[Computational Modeling of Lung Mucosal Immunity](files/bioe104.pdf) (BioE 104)**<br>
I built a 2D model of a bronchiole in COMSOL to study how the airways clear bacteria. The model combines oscillating airflow, diffusion, and antibody binding across airway layers.
