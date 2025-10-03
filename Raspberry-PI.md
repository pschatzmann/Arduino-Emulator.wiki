The Raspberry PI is using Linux and provides the following pins:

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/fda05d5a-36b6-44a4-9646-d071591a1c66" />

### Compile Options

You must set the -DUSE_RPI=ON. E.g:

```bash
cmake -DUSE_RPI=ON -DUSE_HTTPS=OFF -DCMAKE_BUILD_TYPE=Debug ..
```

### Examples

The [specific examples](https://github.com/pschatzmann/Arduino-Emulator/tree/main/examples/raspberry-pi) for the Raspberry PI can be found in the examples directory.


