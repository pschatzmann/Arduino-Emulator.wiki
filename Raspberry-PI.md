## Preconditions
You can run this emulator on an Rasperry PI

- install libgpiod-dev (sudo apt install libgpiod-dev)
- make sure that the -DUSE_RPI cmake option is set to ON

## Pinout

The Raspberry PI is using Linux and provides the following pins:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fda05d5a-36b6-44a4-9646-d071591a1c66" />

### Compile Options

You need to set the -DUSE_RPI=ON option to activate the Linux API E.g:

```bash
cmake -DUSE_RPI=ON ..
```

### Blink Sketch
In linux we can use the [HardwareGPIO_RPI](https://pschatzmann.github.io/Arduino-Emulator/html/classarduino_1_1_hardware_g_p_i_o___r_p_i.html) class: by default the device gpiochip0 is used. If you want to use another device, you can indicate it in the constructor of HardwareGPIO_RPI;

Here is the PulseView output of the [Blink Sketch](https://github.com/pschatzmann/Arduino-Emulator/blob/wrapper/examples/blink/blink.ino)

<img width="1109" height="122" alt="image" src="https://github.com/user-attachments/assets/f542afde-dfe2-4ba6-915d-4fd0aa9f79ef" />

### SPI Sketch

- activate SPI with raspi-config

By default the "/dev/spidev0.0" device is used. Here is the PulseView output of the [SPI Sketch](https://github.com/pschatzmann/Arduino-Emulator/blob/wrapper/examples/spi/spi.ino)

<img width="648" height="483" alt="image" src="https://github.com/user-attachments/assets/61d6e5e8-d494-4904-a65b-d77b3fa1c878" />

### I2C 
- The sketch needs to be run with sudo
- activate I2C with raspi-config

By default the "/dev/i2c-1" device is used. Here is the PulseView output of the [I2C Sketch](https://github.com/pschatzmann/Arduino-Emulator/blob/main/examples/i2c/i2c.ino):

<img width="875" height="114" alt="image" src="https://github.com/user-attachments/assets/66d116c2-6dba-47ef-8aee-e2f1bd2f1cac" />


### UART

- Disable Serial Console in raspi-config (Interface Options > Serial Port)
- Check in /boot/firmware/config.txt that enable_uart=1 is active
- The device /dev/serial0 is used for Serial2 when using -USE_RPI

Here is the Puseview output of the [Serial2 sketch](https://github.com/pschatzmann/Arduino-Emulator/blob/main/examples/serial2/serial2.ino):

<img width="870" height="407" alt="image" src="https://github.com/user-attachments/assets/7f7236cd-ae12-483c-9e62-bbf103cc109c" />
