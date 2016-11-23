Welcome to the USBD_CRC_FreeRTOS wiki!

# 1. Generic LoRaWAN stack
### 1. 1. Default functions for Class A (already included in stack)
### 1. 2. Manually configured AppEUI & AppKey (already included in stack)
### 1. 3. on generic STM32 Nucleo developer kits as a project in Atollic IDE

# 2. Stack changes to support Haxiot sensor device
### 2. 1. Change SX1276 to SX1278 chipset for RF control
### 2. 2. Modify MCU pinout to match Haxiot pintouts
### 2. 3. Add/create 470-478MHz channel plan
### 2. 4. Auto DevEUI assignment using external I2C EUI-64 chip (uses MICROCHIP 24AA02E64T-I/OT)
### 2. 5. OTAA JOIN function updated with retries
### 2. 6. JOIN check function and REJOIN function developed/fixed
### 2. 7. Static configured value for Listen-Before-Talk (LBT) setting (-73 or larger)

# 3. Adhoc support on low-power functionality and code review
### 3.1. TBD - To Be Defined