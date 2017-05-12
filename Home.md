## Integrating this version of wpa_supplicant in your ROM

This documentation is for android Kitkat (tested on 4.4.4) and Lollipop (5.1),
but AOSP did not change much in those areas between versions, although it might be
required to rebase the wpa_supplicant code if upstream requires more recent features.

### Why?

In order to have a fixed wired network connection with an ethernet device.

### Replacing the stock wpa_supplicant

You need to fork this repository and add your repo URL to the android manifest, as for any
other repository.

### Changing parameters in the device-specific tree

You now need to make your board config and scripts use the proper wpa_supplicant driver (wired, in that case) and the right network device, as in the following: 
- [init script](https://github.com/AiC-Project/device_aic-vm/blob/aic-lollipop/goby/init.goby.rc#L32)
- [board config](https://github.com/AiC-Project/device_aic-vm/blob/aic-lollipop/goby/BoardConfig.mk#L57)