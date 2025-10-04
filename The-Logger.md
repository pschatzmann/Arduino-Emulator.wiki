The emulator contains a logger that uses the [ArduinoLogger](https://pschatzmann.github.io/Arduino-Emulator/html/classarduino_1_1_arduino_logger.html) class that can be accessed via the __Logger__ object.
To set the output stream to Serial and log level to Warning you call:

```C++
Serial.begin(115200); // Start serial communication at 115200 baud
Logger.begin(Serial, ArduinoLogger::Warning);
```
The following levels are supported: __Debug, Info, Warning, Error__