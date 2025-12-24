<!---

I should NOT be making this, nor should I HAVE TO DO this.

Jayed Khan, as a human person, and as a maintainer, is despicable.

- [Feeling comfortable about someone's death](https://t.me/Redmi9AOfficial/93383)
- Overall low will to learn + no respect to original commit authors, despite having official status in 2 roms:
+ https://github.com/crdroidandroid/android_device_xiaomi_blossom
+ https://t.me/CherishOS/1783
- not even knowing how to regenerate vendor properly
- Break VoLTE in some way (?)
- bringing dying thermal hal to official?


I'm really don't want to do this anymore, I'm really sorry.
Thank you for reading this.

- fukiame and Namm.

-->

Unified device tree for Xiaomi Redmi 9A family devices (blossom)
================================================================

```
#
# Copyright (C) 2023 The LineageOS Project
#
# SPDX-License-Identifier: Apache-2.0
#
```

## Included devices

### `dandelion`

+ Redmi 9A
+ Redmi 9I
+ Redmi 9I Sport
+ Redmi 10A

### `angelica`

+ Redmi 9C

### `angelican`

+ Redmi 9C NFC

### `cattail`
+ Redmi 9 Active
+ Redmi 9 India
+ Redmi 9A sport
+ Redmi 9AT

### `angelicain`

+ Poco C3
+ Poco C31

## Device specifications

* Rear camera 2, 3 and fingerprint sensor only applies for angelica, angelican, angelicain

| Devices                 | Xiaomi "Blossom"                                            |
| ----------------------- | :---------------------------------------------------------- |
| SoC                     | MediaTek Helio G25 / G35 (12nm)                             |
| CPU (G25)               | 4 x 2.0 GHz Cortex-A53 & 4 x 1.5 GHz Cortex-A53             |
| CPU (G35)               | 4 x 2.3 GHz Cortex-A53 & 4 x 1.8 GHz Cortex-A53             |
| GPU                     | PowerVR GE8320                                              |
| Memory                  | 2GB / 3GB / 4GB / 6GB                                       |
| Shipped Android version | 10, upgradable to 11                                        |
| Storage                 | 32GB / 64GB / 128GB                                         |
| MicroSD                 | Up to 256 GB                                                |
| Battery                 | Non-removable Li-Po 5000 mAh                                |
| Dimensions              | 164.9 x 77.1 x 9 mm                                         |
| Display                 | 720 x 1600 (20:9), 6.53 inch                                |
| Rear Camera 1           | 13 MP, f/2.2, (wide), PDAF                                  |
| Rear Camera 2*          | 2 MP, f/2.4, (macro)                                        |
| Rear Camera 3*          | 2 MP, f/2.4, (depth)                                        |
| Front Camera            | 5 MP, f/2.2, (wide), 1.12µm                                 |
| Sensors                 | Fingerprint (rear-mounted)*, accelerometer, proximity       |

## Note

Although I have access to the original blossom device tree (which is closed-source by its authors for now), I write this tree completely from scratch by reversing and comparing blobs. No code is copied from the original device tree, and I don't read any code in the original tree to create this open-source tree.

So don't expect this device tree will be complete (and ofc it does not have the complete commit history), and it may include some dirty changes extracted from the dump. Also it's just for fun and learning purposes, bcs I am a complete noob. Bugs are expected.

Using [@Sushrut1101](https://github.com/Sushrut1101) (the original blossom device tree developer)'s kernel headers and vendor tree from [xiaomi-mt6765-dev](https://github.com/xiaomi-mt6765-dev) and [Xiaomi-MT6765](https://gitlab.com/Xiaomi-MT6765), since they are already open-source.