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

**THERE IS NO CODE BECAUSE THE ESC DOESN'T REQUIRE IT**

This part is made by using simple components for the steering system (not in BOM):
<img width="1098" height="493" alt="Screenshot 2026-11-07 161606" src="https://github.com/user-attachments/assets/f153a9cf-e782-4fa0-8f36-f52b115f7fe9" />

---

## 4. Theoretical Speed Calculation

**RPM=7.4V*400KV=2960RPM**

**Wheel Diameter=40mm**

<img width="363" height="241" alt="image" src="https://github.com/user-attachments/assets/eec41923-b39a-45af-ba71-5bd964711f80" />

The actual speed will be lower than this about ~20km/h due to friction and air resistance

## 5.Wiring

<img width="1608" height="600" alt="image" src="https://github.com/user-attachments/assets/c3c4d299-10df-47f0-8dc1-7d65ea98ee64" />

## 6. Bill of materials

# RC Car Components & Procurement

**Exchange rate:** Conversion: INR × 0.0106778 = USD
**Total cost:** ₹12,681+790 (3d printed parts) (≈ $137 USD)

| No. | Component | Product Link | Price (INR) | Price (USD) | Qty. |
|-----|-----------|--------------|-------------|-------------|------|
| 1 | 400 KV FLYCCI Motor | [Robotronics](https://www.robotronics.in/product-page/flycci-fpv-brushless-motors-fa3115-400kv) | ₹2,339.00 | $24.98 | 1 |
| 2 | 50A Skywalker ESC | [Robu](https://robu.in/product/hobbywing-skywalker-50a-v2-esc-fixed-wing/) | ₹2,399.00 | $25.62 | 1 |
| 3 | 2S 5200mAh LiPo | [Robokits](https://robokits.co.in/batteries-chargers/drone-batteries/genx-power-premium-lipo-battery/genxpower-7.4v-lipo-batteries/genx-7.4v-2s-5200mah-40c-80c-premium-lipo-lithium-polymer-battery) | ₹2,152.00 | $22.98 | 1 |
| 4 | FlySky CT6B Transmitter + Receiver | [AddMeCart](https://www.addmecart.com/shop/toys-&-games/kids-game/flysky-fs-ct6b-6-channel-rc-transmitter-receiver) | ₹2,295.00 | $24.51 | 1 |
| 5 | Gears | [Alibaba](https://www.alibaba.com/product-detail/Hobby-Rocket-M1-5mm-Bore-Pinion_1601650273623.html) | ₹496.55 | $5.30 | 2 |
| 6 | 3mm Rod | [Amazon India](https://www.amazon.in/gp/product/B0G4XJC4PL) | ₹299.00 | $3.19 | 1 |
| 7 | 5mm Axle | [Amazon India](https://www.amazon.in/Stainless-Smooth-Diameter-Length-Projects/dp/B0FD4BRMB9) | ₹287.00 | $3.06 | 1 |
| 8 | 40mm Wheels (Pack of 4) | [Amazon India](https://www.amazon.in/gp/product/B0F66N4Z78) | ₹676.00 | $7.22 | 1 |
| 9 | MG996R Metal Gear Servo | [Robu](https://robu.in/product/towerpro-mg996r-digital-high-torque-servo-motor/) | ₹235.00 | $2.51 | 1 |
| 10 | PVC Board | [Amazon India](https://www.amazon.in/gp/product/B0BRXZ2QLX) | ₹378.00 | $4.04 | 1 |
| 11 | B3AC Balance Charger | [iFuture](https://ifuturetech.org/product/imax-b3ac-lipo-battery-charger/) | ₹349.00 | $3.73 | 1 |
| 12 | 625 ZZ Ball Bearing (8×22×7mm) | [OnlyScrews](https://onlyscrews.in/products/625-zz-deep-groove-ball-bearing-8x22x7) | ₹20.00 | $0.21 | 1 |
| 13 | M2 × 8mm Phillips Pan Head Screw (Pack of 5) | [OnlyScrews](https://onlyscrews.in/products/m2-x-8mm-phillips-pan-head-ss-304-screw) | ₹10.00 | $0.11 | 5 |
| 14 | M3 × 8mm Grub Screw (Pack of 5) | [OnlyScrews](https://onlyscrews.in/products/m3-x-8mm-grub-screw-ss304-dia-3mm-length-8mm) | ₹8.00 | $0.09 | 5 |
| 15 | Shaft Coupler | [Robokits](https://robokits.co.in/mechanical-parts/coupling-and-springs/blue-aluminum-alloy-motor-shaft-coupling-55mm) | ₹80.00 | $0.85 | 2 |
| 16 | Axle Plastic Sleeve (3mm-5mm) | [Robokits](https://ifuturetech.org/product/3mm-x-5mm-plastic-shaft-sleeve-spacer/) | ₹4.80 | $0.05 | 4 |
| | **TOTAL** | | **₹12,681.70** | **$135.41** | |
| 17 | 3d printed PETG motor mount and 3d printed PETG pillow cover of bearing | | 672 | $7.18 | (price of both) |
| | **TOTAL** | | **₹13,353.7** | **$142.64** | |
*USD prices are approximate, based on the exchange rate of December 29, 2026. Shipping and payment fees are excluded.*

*Note: Screw prices are treated as pack prices (five screws per pack), not multiplied by the quantity column*


---

## 7.Guide to the repo:

1.BOM.md is bill of materials

2.Wiring.md is a pdf file for wiring 

3.all-cad-files.zip.zip is a zip file containing all CAD files,**CLICK VIEW RAW TO DOWLOAD ALL FILES**




