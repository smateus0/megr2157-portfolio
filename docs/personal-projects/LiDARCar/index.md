# LiDARCar Autonomous 3D-Mapping LiDAR Car (ECGR 2161)

![LiDAR Car Full CAD Assembly](lidar_car_overview.png)

Created a Mecanum drivetrain mobile robot capable of turning a 2D **RPLIDAR A1M8** sensor into a dense 3D mapping device using a custom servo mechanism and an **MPU6050** tilt sensor for the 3D conversion. My role: I created the entire mechanical design in **SolidWorks** with a design suitable for PETG-CF and wired up the motors and sensors to the **Raspberry Pi 5**.


- **Course & Scope:** ECGR 2161 Final Team Project (Mechanical Design, Electronics Integration & 3D Point-Cloud Reconstruction)
- **Programs & Hardware Used:** SolidWorks, KiCad, Python, Raspberry Pi 5, RPLIDAR A1M8, MPU6050 IMU, L298N Dual H-Bridge Drivers, MG90S Servos, 12V 1000 RPM DC Motors.
- **Key Achievement:** Generated a **252,000-point** height-mapped 3D classroom reconstruction and merged multi-angle scans using **Iterative Closest Point (ICP)** alignment.

## My Engineering & Design Contributions

- **Chassis Design:** Developed a 306.00 mm x 206.50 mm, 18 mm thick solid PETG-CF structural base plate using SolidWorks, based on the geometry of the 2S/3S LiPo battery packs, Mecanum wheel ground clearance requirements, and the maximum pitch angle of ±82 degrees of the LiDAR unit.


![LiDARCar_overview](LiDARCar_overview.png)


![LiDARCar_overview2](LiDARCar_overview2.png)


- **Dual-Mount Drivetrain & Fastener Optimization:** Developed a dual motor mount assembly (primary shaft-alignment mount and counterbore-based secondary motor mount) along with M3 socket-head cap screws, and took advantage of some counterboring operations to avoid interference from the socket heads with the vertical battery tray walls.



![LiDARCar_overview3](LiDARCar_overview3.png)


![LiDARCar_overview4](LiDARCar_overview4.png)


- **Cable Management & Sensor Packaging:** Designed pass-through wiring pockets in the wheel wells, positioned the Raspberry Pi 5 under the upper LiDAR platform, and included four ultrasonic sensor mounts for future use.


![LiDARCar_overview5](LiDARCar_overview5.png)


- **Powertrain & Sensor Wiring:** Soldered 24-gauge wires to 12V DC motors, connected two **L298N** motor H-bridge driver chips (IN1-4 and PWM ENA/ENB pins) to Raspberry Pi 5, and added I2C (**MPU6050** SDA/SCL) and UART/PWM (**RPLIDAR** TX/RX/MOTOCTL) communication capabilities.


Here is the circuit diagram for two of the four DC motors to the Raspberry Pi 5.


![LiDARCar_overview6](LiDARCar_overview6.png)


## System Architecture & 3D Mapping Results

- **2D-to-3D Pitching Scanner:** Coordinated two MG90S servos using a custom IMU-calibrated lookup table with PI loop control for tilt correction, combining MPU6050 gravitational vectors at 150 Hz and RPLIDAR planar scanning, accounting for the 3 cm sensor offset.


### Video Demo
[Can be found in our Google Drive folder, video labeled "Timelapse_video_LiDAR"](https://drive.google.com/drive/folders/1j_jros9zIEXesS_UdzClqJTqUcgCX5Nm?usp=drive_link)



Panoramic Picture:


![LiDARCar_overview7](LiDARCar_overview7.png)


LiDAR Scan:


![LiDARCar_overview8](LiDARCar_overview8.png)


[LiDAR Scan Website Link](https://claude.ai/artifact/XrJybJBqM2f8Jn2a1nyyrH)


- **Multi-Scan ICP Point-Cloud Merging:** Captured **180,000** primary points and **72,000** tilt-corrected secondary points (**252,000 total**), then rotated the rover 90° and applied **ICP alignment** with 4 cm voxel filtering to eliminate LiDAR blind spots.

## CAD Iterations & Assembly Views

### Final Assembly (Base V3.5)
![LiDARCar_overview9](LiDARCar_overview9.png)


*Final SolidWorks assembly showing the lightweighted PETG-CF chassis, dual motor mounts, battery trays, Raspberry Pi 5 bay, and pitching LiDAR turret.*


### Physical Build & Wiring Integration
![LiDARCar_overview10](LiDARCar_overview10.png)
![LiDARCar_overview11](LiDARCar_overview11.png)


*3D-printed PETG-CF prototype wired with dual L298N motor drivers, 2S/3S LiPo packs, MPU6050 IMU, and Raspberry Pi 5.*


## Video Explanation
[Can be found in our Google Drive Folder, video labeled "LiDARCar.mov"](https://drive.google.com/drive/folders/1j_jros9zIEXesS_UdzClqJTqUcgCX5Nm?usp=drive_link)
