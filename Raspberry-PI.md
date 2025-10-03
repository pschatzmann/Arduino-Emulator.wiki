The Raspberry PI is using Linux and provides the following pins:

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/fda05d5a-36b6-44a4-9646-d071591a1c66" />

### Compile Options

You can set the -DUSE_RPI=ON option to activate the Linux API E.g:

```bash
cmake -DUSE_RPI=ON -DUSE_HTTPS=OFF -DCMAKE_BUILD_TYPE=Debug ..
```

### Blink Sketch

Here is the PulseView output of the [Blink Sketch](https://github.com/pschatzmann/Arduino-Emulator/blob/wrapper/examples/blink/blink.ino)

<img width="1109" height="122" alt="image" src="https://github.com/user-attachments/assets/f542afde-dfe2-4ba6-915d-4fd0aa9f79ef" />




