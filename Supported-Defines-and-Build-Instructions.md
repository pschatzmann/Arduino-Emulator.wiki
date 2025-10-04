## Supported Defines

You can activate/deactivate some functionality with the help of the following defines:

- __USE_RPI__: activates support for Rasperry PI
- __USE_FTDI__: activate FTDI support for the FT2232HL (experimental)
- __USE_REMOTE__: activates support for GPIO/SPI/I2C using UDP or Stream
- __USE_HTTPS__: provide https support using wolfSSL
- __SKIP_HARDWARE_SETUP__: deactivate all GPIO/SPI/I2C implementations
- __SKIP_HARDWARE_WIFI__: deactivate WiFi

## Installation & Build instructions

Execute the following commends in the root where you want to have the project installed:

```Bash
git clone --recurse-submodules https://github.com/pschatzmann/Arduino-Emulator
cd Arduino-Emulator
mkdir build
cd build
cmake -DUSE_RPI=OFF -DUSE_HTTPS=OFF -DCMAKE_BUILD_TYPE=Debug ..
make
```

Adjust the cmake parameters dependent on your requirements.
