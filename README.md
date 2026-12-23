# Physical AI & Robotics

**Jaehyun Kim** · Principal Research Engineer at XYZ · PhD, Brain and Cognitive Engineering, KAIST

I build robot manipulation systems, from GPU contact simulation and demonstration capture to policy training and hardware trials. My work focuses on what happens at contact, when a fingertip compresses, a garment slips, or two hands need to coordinate around a tool.

## Selected projects

Select a title or animation to open the project, including full-length footage and technical notes.

| [**Soft-Contact Dexterous RL**](https://github.com/aibrainarchitect/soft-contact-dexterous-rl) | [**Bimanual Cloth Folding**](https://github.com/aibrainarchitect/bimanual-cloth-folding) |
| :--- | :--- |
| [![Simulated Wuji Hand 2 lifting tableware](previews/soft-contact.gif)](https://github.com/aibrainarchitect/soft-contact-dexterous-rl) | [![Simulated garment folding with two grippers](previews/cloth-folding.gif)](https://github.com/aibrainarchitect/bimanual-cloth-folding) |
| **99.7% success in simulation** · Single-task cup and bowl benchmark | **50 → 25 seconds per fold** · 96% success on hardware at 2× speed |
| I modeled how Wuji Hand 2 pads deform under load and optimized GPU simulation for contact-aware reinforcement learning. | I led improvements to data sampling, policy training and motion filtering. The preview shows the separate cloth simulation benchmark. |
| PhysX FEM · Sim-to-real · Contact mechanics | VLA policies · Adaptive velocity control · Online RL research |

| [**Five-Finger Manipulation Between Pegs**](https://github.com/aibrainarchitect/dexterous-manipulation-between-pegs) | [**Robotic Craftsmanship**](https://github.com/aibrainarchitect/robotic-craftsmanship) |
| :--- | :--- |
| [![Five-finger hand closing around a bowl on hardware](previews/five-finger-grasp.gif)](https://github.com/aibrainarchitect/dexterous-manipulation-between-pegs) | [![Close-up of fingers pressing the seam beside the iron](previews/fingertip-press.gif)](https://github.com/aibrainarchitect/robotic-craftsmanship) |
| **Hardware trial** · Reduced speed for safety | **Simulation study** · A master dressmaker’s ironing technique |
| I developed hand retargeting for a five-finger robot. The clip shows the grasp. Ongoing work combines motion planning and residual RL to clear conveyor pegs during extraction. | I studied how a dressmaker guides fabric with one hand while pressing a seam with the other, then reproduced the coordination in a dual-arm simulation. |
| Teleoperation · Grasp planning · Residual RL | Newton VBD · Fabric simulation · Bimanual control |

## Engineering notes

- **Simulation efficiency** · The estimated GPU budget for a soft-contact development cycle fell from 1,152 to 48 GPU-hours after adjusting data collection and the training curriculum. [Compare configurations at equal collection volume](https://github.com/aibrainarchitect/soft-contact-dexterous-rl#training-budget-and-iteration-time).
- **Folding at speed** · [XYZ’s engineering article](https://medium.com/@XYZ_Inc/breaking-the-speed-limit-in-robotic-cloth-folding-a-2x-acceleration-journey-83d8c09104b7) explains how asynchronous inference, filtering and speed control affected the real robot.

[GitHub profile](https://github.com/aibrainarchitect) · [LinkedIn](https://www.linkedin.com/in/aibrainarchitect/)
