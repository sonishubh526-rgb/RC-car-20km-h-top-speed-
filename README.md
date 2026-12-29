# RC Car – 20 km/h Top Speed

A custom-built RC car designed to achieve a target top speed of **20 km/h**.

---

## 1. Why I Made This
I am a beginner at this hardware stuff and this is is my first project,I wanted to actually start and also end a project,So i thought an rc car maybe the best choice for me,I just wanted to get the hang of hardware with this project

---

## 2. How It Works

The car consists of four main systems:

### 2.1 Signal and Control

Pretty standard,2.4gHZ transmitter send signal to the reciever which then sends it to the ESC and operates the motor,

The reciever also commands the Servo

### 2.2 Power System

The car is powered by a **2S 5200mAh LiPo battery**, providing a nominal voltage of 7.4V.

### 2.3 Drivetrain

The 400 KV motor has a 26T pinion gear on its shaft which spins the identical 26T spur gear in whose bore the 5mm passes through axle (The axle then goes through a ball bearing which has a custom 3d printed pillow),Then the axle passes through a 5mm to 5mm coupler,because the bore of the wheel is 3mm,there is a 3mm to 5mm plastic sleeve on top of the 3mm rod (wheel bore to coupler) which makes it fit in the coupler,and spinning the 40 mm wheel!

### 2.4 Drivetrain Clearance

A CAD screenshot is included to verify component placement and ensure that the drivetrain components do not collide.

![Drivetrain clearance](https://github.com/user-attachments/assets/46c3ab5f-5cff-4aaa-a88e-2ab1c2469dcf)

### 2.5 Steering System

Only the front 2 wheels steer,The steering system is not perfectly mapped in the chasis sketch as it is mainly made of PVC sheets ,It is inspired from the steering system of this video: https://youtu.be/4IBQfQnRs_8?si=-K6ShauGB_TjVjt3
this is the full steering system:

<img width="1070" height="517" alt="Screenshot 2026-11-07 161717" src="https://github.com/user-attachments/assets/fddc22f6-5632-4e3a-a7aa-35a930d9997e" />
---

## 3. Some useful points 
| Parameter | Specification |
|---|---|
| Chassis material | 5mm PVC sheet |
| Overall dimensions | 39 × 15 cm |
| Wheel diameter | 40mm |
| Number of bearings | 1 |
| Motor mount | 3D printed |
| Bearing pillow cover | 3D printed |
| Chassis fabrication | Manual cutting |
| Steering mechanism | PVC sheets and simple mechanical components |

This part is made by using simple components for the steering system (not in BOM):
<img width="1098" height="493" alt="Screenshot 2026-11-07 161606" src="https://github.com/user-attachments/assets/f153a9cf-e782-4fa0-8f36-f52b115f7fe9" />

---

## 4. Theoretical Speed Calculation

**RPM=7.4V*400KV=2960RPM**

**Wheel Diameter=40mm**

<img width="363" height="241" alt="image" src="https://github.com/user-attachments/assets/eec41923-b39a-45af-ba71-5bd964711f80" />


---



