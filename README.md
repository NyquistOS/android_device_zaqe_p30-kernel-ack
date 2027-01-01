# Prebuilt Android Common Kernel for the ZAQE P30

Prebuilt Android Common Kernel (Linux 6.18.39, `android17-6.18`, Kleaf
build, clang r596125) for the P30, the kernel `BoardConfig.mk` builds
with.

| File                       | Contents                                                  |
|----------------------------|-----------------------------------------------------------|
| `Image.gz`                 | Kernel image, gzip-compressed                             |
| `dtb/mt6765-zaqe-p30.dtb`  | SoC and board device tree, in a DT table with one entry   |
| `dtbo.img`                 | Board overlay, in a DT table with one entry, id 0         |
| `kernel.config`            | Kernel configuration                                      |
| `modules/`                 | Modules, split by partition, each with its `modules.load` |

The modules are signed with the NyquistOS module signing key
(`CONFIG_MODULE_SIG_FORCE`, SHA-256) and must be installed unstripped.

## Source

This is the output of `//devices/zaqe/p30:zaqe_p30_dist`, copied unchanged
from the dist directory `ack-p30-vm` (2026-12-29),
built from the contents of these commits:

| Repository                | Branch         | Commit       |
|---------------------------|----------------|--------------|
| `kernel_common`           | `nyquist-24.0` | `7f55d502f4` |
| `kernel_devices_zaqe_p30` | `nyquist-24.0` | `46ebc54`    |
| `kernel_gpu_img_rogue`    | `nyquist-24.0` | `912537996b` |
| `kernel_gpu_mediatek`     | `nyquist-24.0` | `e961e11782` |

Against the previous prebuilt (`p30-gauge1`, `kernel_common` at
`b5c7be4f4e`):

- Freeze TCPM and delayed Type-C work during suspend and report port
  activity to the power manager.
- Stop Wi-Fi periodic work before the fallback to full power-down.
- Use the fuel gauge's 16 Hz sample counter for average current.
- Give SYSPLL its own clock ID, handle deferred CCI probing and the
  optional MSA311 supply, and separate the audio debugfs directories.
- Leave VBUS switching to the port driver when MUSB uses a role switch.
- Initialize the AFE register cache from nonvolatile reset values while
  the hardware is powered.
- Request the audio IRQ disabled and drain it before the regmap goes
  offline. Clear stale distributor state after the audio reset and while
  the connectivity MCU is still held in reset.
- Preserve the VMODEM supply on the P30 with the modem domain off.
  The PMIC retains its sleep control of the regulator.
- Document the infrastructure controller and system heap modules.

In the PowerVR driver, first open and system suspend now coordinate
when firmware initialization is deferred. If the device is still unopened
and the platform confirms that the GPU is off, the driver keeps clients
blocked across sleep and leaves the GPU off until its first open.

The previous build (`p30-gauge1`) changed the following relative to
`p30-drain1` at `600bef381d`.

- Fuel gauge (`313adcee1d`, `b5c7be4f4e`): it takes the battery for the
  2500 mAh one that it is, not for one of 2970 mAh, and learns its capacity
  from the start of a discharge. The player went from 14 % to empty at once
  before.

The prebuilt before that (`p30-drain1`) changed, against `p30-perf1`
(`271101c8f7`):

- Wi-Fi battery drain (`b284bb5288` to `600bef381d`): with Bluetooth in use,
  the radio stayed awake after the Wi-Fi was switched off, had no network
  while the player slept, or had hung, and the player drew 59 to 115 mA
  asleep instead of 14 mA. A few slow downloads no longer use up the DMA
  memory of the Wi-Fi, which is what made it hang.

The one before that (`p30-perf1`) changed, against `p30-splash2`
(`89dc0c3549`):

- DRAM (`ec45d61593` to `271101c8f7`): the CPUs request a DRAM frequency
  that goes with their own. It stayed at the lowest one before, unless a lot
  of data moved.

The one before that (`p30-splash2`) changed, against `p30-chg3`
(`fabe7cb105`):

- Display (`f6d38ea0d0` to `89dc0c3549`): the drivers take the display over
  while it shows the logo of U-Boot, which stays until the first frame of the
  boot animation, the charging screen or recovery. The display went dark for
  about 15 seconds before.

The one before that (`p30-chg3`) changed, against `p30-rc12`
(`ee8bf4cee9`):

- Charging (`c0a5a86be5`, `1f4e1dd8ff`, `fabe7cb105`): it stops while the
  battery is colder than 0 or hotter than 50 degrees Celsius, as on the
  stock firmware, also during a sleep. Nothing stopped it before.
- USB (`cd6ecd236a`): after a sleep with a computer attached, the gadget could
  connect but pass no data until a reboot.

The prebuilt before that (`p30-rc12`) changed, against `p30-rc9`
(`kernel_common` at `58a762375c`):

- CPU idle (`3717b1ef53`): idle CPUs and clusters lose their power. This
  kernel must run with the BL31 of `NyquistOS/trusted-firmware-a` at
  `ba729ebae` or newer: older ones refuse these idle states, and the CPUs
  then never sleep.
- Battery gauge (`5154aa0f91`): the charge counter was read wrong, and the
  battery level could jump to 1 % with the battery full.
- Wi-Fi sleep (`0e95686aa1`): the driver took its own suspend commands for
  a wake-up, and most system suspends were refused.
- Wi-Fi reset (`ee8bf4cee9`): after a reset of the subsystem, the station
  connects anew at once instead of losing its traffic for some 20 seconds.

The one before (`p30-rc9`) changed, against `p30-trusty-final`
(`kernel_common` at `6a50a84a20`):

- CPU clocks and rails (`b77b1ab973`..`606d0b58b9`, `00049ca92c`): the
  CPU and CCI PLLs hop to their new rate instead of being relocked, and
  one regulator coupler steps the Vproc and Vsram pair that both clusters
  and the CCI share. The phone locked up at random before.
- Sleep (`7d83af6fbd`, `7209edd9fb`, `35fa07af57`, `1c5d84515a`,
  `58a762375c`): the watchdog covers the reboot and the sleep
  transitions, and USB works again after every sleep. The USB controller
  and its PHY are off while the port is unused. Wi-Fi no longer refuses
  one sleep in ten.
- Temperatures (`6e9bab65ba`): the calibration is applied, which was
  ignored: they read 16 to 20 degrees too low. Trip points interrupt
  instead of being polled.
- Display and touch (`33be28ebdd`, `5ad6920a72`, `e9f475417d`): the
  display engine and the touch controller are off with the screen, and
  the touch controller no longer delays the display when it comes on.
- Radios (`554fd319e8`, `a9352bf403`, `f03f579438`, `3dd9313d98`):
  Bluetooth data moves by DMA, Wi-Fi sleeps while idle, and the soft AP
  delivers broadcasts and no longer stalls during uploads.
- PMIC accesses (`fcb601daa8`) no longer sleep for a few microseconds.

The one before (`p30-trusty-final`) changed, against `p30-final`
(`kernel_common` at `59c4939815`, `kernel_devices_zaqe_p30` at `5f19489`):

- Trusty (`d7e0f772fb`, `d11db3423f`, `6a50a84a20`, `ec38fb8`): the
  Trusty driver of AOSP `kernel/common-modules/trusty` at `753a37b7fde4`
  (`main-kernel-2026`), unchanged, with the ARM FF-A driver, as modules
  in vendor_dlkm. The boot firmware runs Trusty as an FF-A secure
  partition under the TF-A EL3 SPMC; the `trusty-ffa` DT node describes
  it, with the non-secure SGI 13 as Trusty's doorbell, since that SPMC has
  no FF-A notifications. Android's KeyMint, Gatekeeper and secure storage
  reach Trusty through `/dev/trusty-ipc-dev0`.

The one before (`p30-final`) changed, against `p30-pm3`
(`kernel_common` at `538b8f79bb`, `kernel_devices_zaqe_p30` at
`31317cc`):

- The video decoder (`ad456d6233`, `b8d76ecfc0`..`72c9edccdc`,
  `5f19489`): the MediaTek video codec driver with a firmware-less
  backend, and the MT6765 decoder as a V4L2 stateless decoder for H.264,
  HEVC and MPEG-2, which the CPU programs directly (the SoC has no video
  co-processor). Its DT node lists every port of larb1, which the
  upstream IOMMU links it to, and describes its interrupt as active low,
  which it is. The driver clears an interrupt that arrives with no decode
  running instead of dereferencing a null context. Loaded from
  vendor_dlkm with the V4L2 H.264 and VP9 helpers. Through the Codec2
  V4L2 component, 130 of the 135 JVT-AVC_V1 H.264 conformance bitstreams
  and 129 of the 147 JCT-VC-HEVC_V1 ones decode bit-exact; the others use
  FMO or SP slices, Main 10, or more than the 8704 macroblocks of the
  core. MPEG-2 frame pictures up to 1920x1080 decode within the IDCT
  accuracy MPEG-2 allows; field pictures are untested.
- USB peripheral data moves through the QMU, the MediaTek queue
  management unit of the MUSB controller, instead of one DMA transfer per
  request (`4959467c04`, `59c4939815`). The gadget keeps the system awake
  while its function driver is changing (`ba23aba294`), and the MediaTek
  glue puts its PHY and runtime PM reference on removal (`cd674651c0`,
  `2d93aa5b01`).
- The in-kernel certificate list is parsed past its padding
  (`d3b9c2f9fd`). The loader took the zero bytes that align the module
  signing certificate for another certificate, and every boot reported
  "Problem parsing in-kernel X.509 certificate list".
- USB host: a port in the host role with no device attached (an OTG
  adapter with nothing plugged into it) no longer keeps the system awake
  (`783c7efc71`). MUSB refused to suspend its bus while it waited for a
  device, which failed every system suspend.
- A comment of the jack detector reworded for checkpatch (`7e773b814d`).

The prebuilt before that (`p30-pm3`) changed, against `p30-audio5`
(`kernel_common` at `2b6a1acea2`, the others as above):

- Unused clocks and power domains are switched off
  (`b378e66451`, `c7750b97ec`). Two devices kept the `sync_state()` of
  their clock providers pending for good, which held every clock that was
  on at boot and made genpd keep every domain powered:
  - The display dither had no driver, so its clock consumer link never
    resolved. It has one now (`mtk_disp_dither.c`), a component of the
    display pipeline like the other engines.
  - The SCPSYS syscon, a proxy consumer of the clocks of its power domain
    subnodes, was never bound. A driver that only populates its children
    binds it now.

  With both, and with the 8250 core's UART (`8250.nr_uarts=1` on the
  command line, in `BoardConfig.mk`), no `sync_state()` stays pending:
  the vcodec, cam, isp and mfg domains are off while unused, and the
  clocks running at idle drop from 152 to 50.
- The AFE keeps the infra audio 26 MHz clock on while it runs
  (`538b8f79bb`). It was only a supply of the ADDA capture path, and
  playback depended on it staying on from boot, which it no longer does.

Before that (`p30-audio5` against `p30-alpha2`, `kernel_common` at
`4b6012695a`, `kernel_devices_zaqe_p30` at `85168cb`, the others as
above):

- Audio (`00279c69cd` to `2b6a1acea2`, `31317cc`), as modules in
  `vendor_dlkm`, loaded after `clk-mt6765-audio.ko`, which adds the AFE:
  - The MT6765 AFE (`snd-soc-mt6765-afe.ko`): the DL1 and DL2 playback
    and VUL and AWB capture memifs, the I2S1 and I2S3 engines, and the
    ADDA uplink from the MT6357 over MTKAIF at 8, 16, 32 or 48 kHz. The
    I2S bit clocks come from the HD engen on APLL1, retuned for the
    44.1 kHz and 48 kHz rate families.
  - The card, "ZAQE P30" (`mt6765-mt6357.ko`): DL1 through I2S1 to two
    ES9018K2M in dual mono (`snd-soc-es9018k2m.ko`) and the WSP6580Q
    switch (`snd-soc-wsp6580q.ko`) to the jack; the built-in microphone
    on AIN0 and the headset's on AIN1 through the MT6357 codec
    (`snd-soc-mt6357.ko`); the MTKAIF pins, muxed while the uplink runs.
  - The MT6357's jack detection (`snd-soc-mt6357-accdet.ko`): plugs,
    headset or headphones, the microphone ground swap switch, the four
    buttons, and wake-up on a plug or removal.
  - Fixes to the ES9018K2M driver (the device tree's channel names, the
    measured sample rate) and to the MT6357 codec (the right ADC's input
    register).
- Device tree binding fixes for the board: raw MT6765 drive strengths,
  the bootloader's MMC pinctrl states, and `#io-channel-cells` of the
  ADC thermal sensor.

Before that (`p30-alpha2` against `p30-alpha1`, `kernel_common` at
`4a86150cd9`, the others as above):

- Framebuffers can be as small as 1x1. The 64x64 default kept the status
  bar (36 pixels high) and the navigation bar (42) from being added as
  framebuffers, so the composer drew both with the GPU (`4b6012695a`,
  `mediatek-drm.ko`).

Before that (`p30-alpha1` against `p30-bt14`, `kernel_common` at
`4a463f32a0`, `kernel_devices_zaqe_p30` at `9cd1df8`, the others as
above):

- Reboot modes: `mtk_wdt.ko` writes the mode of a reboot to the low bits
  of the watchdog's NONRST2 register, where U-Boot reads it, from the
  `mode-recovery` and `mode-bootloader` properties of the watchdog node
  (`bc2b00ed26` to `cd203cde84`, `85168cb`). It needs `reboot-mode.ko`,
  which loads before it in the vendor ramdisk.
- BL31's log, with the SPM's wake-up status after each system suspend,
  is in debugfs as `mtk_atf_log` (`593f8009d0`, `6db5095d0e`,
  `mtk-atf-log.ko` in `vendor_dlkm`).
- A plane's alpha reaches the OVL as its high byte. The low byte of the
  16-bit property was programmed, so a window fading in on an overlay,
  such as the brightness dialog, blinked (`4a86150cd9`,
  `mediatek-drm.ko`).

Before that (`p30-bt14` against `p30-fg`, `kernel_common` at
`d2999d350f`, `kernel_devices_zaqe_p30` at `f8f90cd`, the others as
above):

- Bluetooth: the CONNSYS core (`mtk-connsys.ko`) and its Bluetooth
  driver (`btmtkconnsys.ko`), with their device tree nodes
  (`9932207f36` to `e23ce6150b`, `55f4fb2`). The core handles the
  power, clocks and memory of the connectivity subsystem, the BTIF, STP
  and WMT, the ROM, RAM and MCU patches, and the calibration. The driver
  is an HCI device that takes the factory address and radio settings from
  userspace (`connsys_nvram`). The BTIF and watchdog interrupts are
  active-low.
- The CONN power domain protects the infra bus ports of CONNSYS as the
  vendor's power sequence does (TOPAXI_PROTECTEN ports 13, 14 and 16,
  TOPAXI_PROTECTEN_1 port 18). It used to set the camera's port 21
  instead of its own port 16; that port now goes to the CAM domain, with
  port 19 (`b1d163ff8e`, in the kernel image).
- Wi-Fi: the CONNSYS WMAC, an MT7663 core, driven by mt76: `mt7615e.ko`
  with its MT6765 glue, `mt7615-common.ko`, `mt76.ko` and
  `mt76-connac-lib.ko`, on `cfg80211.ko` and `mac80211.ko`, all in
  `vendor_dlkm` (`b47935c8d9` to `11ba318b62`, `9cd1df8`). The DTB gains
  `wifi@18000000` and its `restricted-dma-pool`. cfg80211 enters the
  kernel config, so every module is rebuilt, the GKI ones in
  `system_dlkm` included.
- Soft AP and P2P GO on the channel-manager firmware: BSS activation, a
  granted channel and beacon content as the vendor driver sets them up,
  with no BSS_INFO_UPDATE, at whose first beacon that firmware asserts
  (`86f2d2a0f9`, `b7ac526898`). The Wi-Fi also restarts cleanly after a
  CONNSYS reset (`4a463f32a0`).
- System suspend with CONNSYS powered.
  - The CONN domain is ACTIVE_WAKEUP (`4388f16fbf`, in the kernel
    image). Over a system sleep the core is always in the wakeup path, so
    genpd leaves the domain as it is: on for a powered subsystem, whose
    firmware sleeps and wakes the system through the BGF interrupt, and
    off otherwise.
  - A power-off during a sleep transition, such as Wi-Fi's from its
    suspend callback, keeps the subsystem up with its firmware asleep
    until the transition ends (`366b3bffdd`). Before, it cut the analog
    supplies under a domain that cannot go off then, and the next power-on
    (after the resume, or after an aborted suspend) found the MCU silent.
  - Only what the firmware starts is a wakeup event, so CONNSYS no longer
    aborts suspends or keeps a wakeup source active.

Before that (`p30-fg` against `p30-pwm`, `kernel_common` at
`2829b035ef`, `kernel_devices_zaqe_p30` at `79268e0`, the others as
above):

- The battery has a fuel gauge: the MT6357's coulomb counter, with the
  battery's voltage, its temperature through its thermistor and the OCV
  tables of the stock profiles, and its state kept in the RTC across
  reboots (`1999fbe68d` to `d2999d350f`, `mt6357_fuel_gauge.ko`,
  `thermal-generic-adc.ko`, `rtc-mt6397.ko`, `mt6397.ko`, the DTB).
  The power-supply core gives each supply on a node that
  `power-supplies` refers to an entry of its own: the BQ25601 registers
  two on its node, which overflowed the list of the gauge's suppliers and
  oopsed at its first lookup (`88ba24dcfa`, in the kernel image).
  The PMIC's AUXADC scales its readings to the resolution of its ADC; they
  came out 2^12 to 2^15 times too large (`1489033c4c`,
  `mt6359-auxadc.ko`).
- The I2C controllers work. Their AP DMA has no asynchronous mode, which
  the MT8192 data they were given programs, so every transfer timed out:
  the touchscreen, the accelerometer, the charger and the USB Type-C port
  controller never probed (`ea65a02155` to `53ddf156c5`,
  `i2c-mt65xx.ko`, the DTB). Neither did I2C1 at all: the regulator core
  took the port controller's `vbus-supply` for the bus's own, a
  regulator of the charger on that very bus (`7c763286b0`).
- The power key reports its release. The MT6357 raises separate press
  and release interrupts; only the press one was used, so every release
  was lost and a tap that woke the phone read as a long press
  (`5cc291f824`, `5002bf7d8e`, `mtk-pmic-keys.ko`).

Before that (`p30-pwm` against `p30-mutex`): the backlight follows the PWM. The
MT6765 display PWM is the MT8183 one, whose settings take effect only with
double buffering turned off in its debug register; the driver latched
them through a commit register that does nothing on this SoC, so the
backlight kept the duty cycle the bootloader had set, never dimmed or
turned off with the screen, and stayed off once a system suspend had
reset the PWM (`8bac9ad1ca`, `0a4bc86c03`, `2829b035ef`). The device
tree change is in `dtb/`, the driver `pwm-mtk-disp.ko` in the vendor
ramdisk.

Before that (`p30-mutex` against `p30-musbws`): the display mutex drives
the DSI. On MT6765 the DSI is one of the mutex's modules (bit 16 of MOD0)
as well as its start of frame; the driver only set the start of frame,
and the bit the bootloader leaves set covered for it until the first
system suspend switched the MM power domain off (`4157813d59`,
`4f3a7ff577`).

Before that (`p30-musbws` against `p30-ged3`): the MUSB gadget keeps the
system awake from the bus reset with which a host starts using it until
the host disconnects or suspends the bus, and lets it sleep when the
Type-C port leaves the device role (`4c3e18fdc5`, `c9470d70ec`).

The GPU repositories are on NyquistOS at the commits above. The
`kernel_common` and `kernel_devices_zaqe_p30` commits since `p30-fg` are
local and not pushed yet. `ged.ko`
reaches `vendor_dlkm` only with a `super` that is built with this kernel.

The prebuilt is meant for U-Boot (BL33 at EL2), so `kvm-arm.mode=protected`
from the built-in command line takes effect.

The build is not stamped, so the version string reads
`6.18.39-android17-6-maybe-dirty-4k`; the commits above are those it was
built from.
