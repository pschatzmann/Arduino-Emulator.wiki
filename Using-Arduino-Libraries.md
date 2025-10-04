I am providing a cmake include that makes the use of __Arduino libraries__ quite simple. 
Here is an example how you define a library that will be installed from github:
```cmake
# add the arduino-SAM library
include(${CMAKE_SOURCE_DIR}/ArduinoLibrary.cmake)
arduino_library(sam "https://github.com/pschatzmann/arduino-SAM")
```
Alternatively you can point to an existing directory.

After this, you can add __sam__ in the __target_link_libraries__ command. 

A [complete example](https://github.com/pschatzmann/Arduino-Emulator/tree/main/examples/using-arduino-library) can is available in the examples directory.



