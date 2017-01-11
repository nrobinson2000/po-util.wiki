Here are some solutions for some common problems that can be experienced while using po-util.

### *I am getting weird errors.*

Whenever you change your the project folder you are working on or change the device type that you are working with, you will need to clean the firmware.

To solve this, `cd` to your project folder and run:

```bash
$ po <DEVICE-TYPE> clean
```
  


### *My device will not automatically go into DFU mode.*

[You need to update the system firmware of your device.](https://github.com/nrobinson2000/po-util/wiki/macOS-Guide#update-device-firmware)
