# The Microcontroller: STM32F446RET6
I chose this microcontroller as it was readily available at the time I was working on this project. It is more than capable of handling all the needs of this module. I allocated all but 3 pins to relevant Sensors, Buses or External Interrupts so there is little margin for adding additional features on this model.

## Data Sheets and Reference Manuals
Here are all the relevant documents you can use to work with this mpu.
* <a href="https://www.st.com/resource/en/datasheet/stm32f446re.pdf">STM32F446RETx Datasheet</a>
* <a href="https://www.st.com/resource/en/reference_manual/dm00135183-stm32f446xx-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf">STM32F446xx Reference Manual</a>

# Sensors
I chose a variety of sensors for this project to account for a full picture of the environment during flight. In this section you will find all the documentations for each sensor as well as a short specification preview.

## H3LIS200DLTR [ACCELEROMETER]
I chose this accelerometer due to its high G measuring capability, it can toggle between 100 & 200 g maximum measurements therefore it is great for measuring vertical acceleration.

| Description     | Value |
| ----------- | ----------- |
|  **Voltage**    | 2.16V - 3.6V|
|  **Com Prot.**  |   **I2C**/SPI   |
|  **Operation**  | ±100g/±200g |
|  **Temp Range** | -40 to +85 C|

* <a href="https://www.st.com/resource/en/datasheet/h3lis200dl.pdf">H3LIS200DLTR Datasheet</a>
* <a href="https://www.st.com/en/mems-and-sensors/h3lis200dl.html#documentation">H3LIS200DLTR Vendor Page</a>

## I3G4250DTR [GYROSCOPE]
I chose this as a primary gyroscope with a backup point of information, the IMU.

| Description     | Value |
| ----------- | ----------- |
|  **Voltage**    | 2.4V - 3.6V|
|  **Com Prot.**  |   **I2C**/SPI   |
|  **Operation**  | 245/500/2000 dps |
|  **Temp Range** | -40 to +85 C|

* <a href="https://www.st.com/resource/en/datasheet/i3g4250d.pdf">I3G4250DTR Datasheet</a>
* <a href="https://www.st.com/en/mems-and-sensors/i3g4250d.html#documentation">I3G4250DTR Vendor Page</a>

## LIS3MDL [MAGNETOMETER]
This sensor doesn't have any redundancies, I added it to attempt to get 9DoF telemetry data from the whole set providing a more clear picture for the state of the rocket.

**NOTE** THIS SENSOR CAN BE LEFT UNSOLDERED AS IT IS AT THE EDGE OF THE I2C BUS

| Description     | Value |
| ----------- | ----------- |
|  **Voltage**    | 1.9V - 3.6V|
|  **Com Prot.**  |   **I2C**/SPI   |
|  **Operation**  | ±4/±8/±12/±16 gauss |
|  **Temp Range** | -40 to +85 C|

* <a href="https://www.st.com/resource/en/datasheet/lis3mdl.pdf">LIS3MDL Datasheet</a>
* <a href="https://www.st.com/en/mems-and-sensors/lis3mdl.html#documentation">LIS3MDL Vendor Page</a>

## MPL3115A2 [ALTIMETER/BAROMETER/TEMPERATURE]
I chose this specific IC due to its high operating range, and due to the variety of data it can produce.

| Description     | Value |
| ----------- | ----------- |
|  **Voltage**    | 1.95V - 3.6V|
|  **Com Prot.**  |   **I2C**/SPI   |
|  **Pres Range**  | 20 kPa to 110 kPa |
|  **Alt Range**  | –698 to 11,775 m |
|  **Temp Range** | -40 to +85 C|

* <a href="https://www.nxp.com/docs/en/data-sheet/MPL3115A2.pdf">MPL3115A2 Datasheet</a>
* <a href="https://www.nxp.com/products/sensors/pressure-sensors/barometric-pressure-15-to-150-kpa/absolute-digital-pressure-sensor-20-to-110-kpa:MPL3115A2">MPL3115A2 Vendor Page</a>

## HDC1080 [TEMPERATURE / HUMIDITY]
I chose this module as it was available at my pcb manufacturer at the time of building, it offers an additional humidity sensor and is backed up by the altimeter temp sensor.

| Description     | Value |
| ----------- | ----------- |
|  **Voltage**    | 2.7V - 5.5V|
|  **Com Prot.**  |   **I2C**   |
|  **Temp Range** | -40 to 125 C|

* <a href="https://www.ti.com/lit/ds/symlink/hdc1080.pdf?ts=1670257335097">HDC1080 Datasheet</a>
* <a href="https://www.ti.com/product/HDC1080">HDC1080 Vendor Page</a>

## BMI270 [IMU]
All rounder 6DoF IMU great replacement for the TDK ones that seem to be no longer supported. Spent quite a while choosing the right one, in the next versions I might opt for a 9DoF sensor and try to omit the magnetometer.

| Description     | Value |
| ----------- | ----------- |
|  **Voltage**    | 1.71V - 3.6V|
|  **Com Prot.**  |   **I2C**/SPI   |
|  **Acc Range**  |   ±2g/±4g/±8g/±16g   |
|  **Gyro Range**  |   ±125dps/±250dps/±500dps/±1000dps/±2000dps   |
|  **Temp Range** | -40 to 125 C|

* <a href="https://datasheet.lcsc.com/lcsc/2207152130_Bosch-Sensortec-BMI270_C2836813.pdf">BMI270 Datasheet</a>
* <a href="https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/">BMI270 Vendor Page</a>