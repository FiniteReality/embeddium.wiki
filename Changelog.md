## 0.2.1

* 1.20 - tweak the new full-precision vertex format for slightly better performance on some GPUs
* 1.20 - fix a couple more VertexBufferWriter crashes

## 0.2.0

* 1.18+ - restore ability to disable Sodium's compact vertex format. This will increase VRAM usage, and will almost certainly have a negative impact on FPS, so the default has not changed. However, disabling it should **fix many issues with z-fighting**, and on 1.20, reduce the flickering seen with dynamic lights mods.

  Great care has been taken to avoid breaking addons, but in the case that a Forge addon did break please open an issue. Note that Iris (and thus Oculus) is hardcoded to assume the compact vertex format is being used, so for compatibility this option will only have an effect if Oculus is not installed.

  This option can be found in Video Settings -> Performance.
* All - prevent game from crashing if config file is corrupt
* 1.16-1.19 - fix some particles being invisible

## 0.1.16

* 1.20 - fix VSync being broken by Forge on second startup
* 1.20 - fix model data being retrieved using wrong BlockRenderView

## 0.1.15

* 1.19 - handle Forge's AO flag on quads correctly (from Rubidium)
* 1.19 - fix crash with latest Snow Real Magic version
* 1.20 - fix NullPointerException when rendering some blocks

## 0.1.14

* All versions - fix crash with Plasmo Voice, and any mod that creates unusual vertex formats

## 0.1.13

* 1.20 - fix issue introduced in 0.1.12 with block shading in inventory
* 1.20 - fix crash with mods implementing the *new* Sodium vertex API

## 0.1.12

* All versions - fix shading being incorrect on objects in the world under certain conditions
* All versions - significantly improve performance of vanilla's BufferBuilder (preliminary testing suggested a minimum 10-20% improvement around lots of Create blocks)

## 0.1.11

* 1.18+ - tweak fog shader logic for better parity with vanilla, fixing some mod compat issues

## 0.1.10
* 1.19 & 1.20 - update faked Rubidium mod version for addons that updated to the new version

## 0.1.9

* 1.16 - hotfix for Magnesium/Rubidium Extras being broken by 0.1.8
* 1.20 - **support new Oculus version, restoring shader support**
* 1.20 - possible fix for some complex blocks occasionally rendering incorrectly on initial chunk load
* 1.20 - merge Sodium 0.5.3

## 0.1.8

* 1.16 & 1.19 - updated to be compatible with latest Oculus version
* 1.19 & 1.20 - support Forge custom cloud rendering (from Rubidium)

## 0.1.7

* 1.20 - made an internal change to assist CreativeMD with LittleTiles compatibility
* All - items now support Forge emissive lighting

## 0.1.6

* All - improved entity culling to handle entities with infinite bounding boxes. This fixes some Mahou Tsukai entities being invisible, and probably other things.
* 1.20 - made mods using dynamic lights work properly again.
* 1.20 - made mods replacing vanilla biome colorizers work properly.