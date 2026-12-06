# Echo Dot 4th gen, 2020 (`brownie`)

Model B7W64E (the unit itself reports `ro.product.model` = `AEOBN`), MediaTek MT8512, Fire OS
6.5.7.5 (`NS6575`/8349, 2026-10-27), Android 7.1.2, ARM32 bionic, `ro.product.device` =
`brownie`. The fingerprint is
`Amazon/brownie_mt8512_nand/brownie:6.0/NS6575/8349N:user/amz-p,release-keys`
(`evidence/props.txt`).

**Status (2026-12-05): the port runs, on one unit.** Rooted by hand through Firebreak's preloader
window, that unit boots `hassmic` from `system_b` as a satellite: Pryon's wake word, the
microphones, the speaker, the ring as an RGB `light` in Home Assistant (the live ring: a
color file per LED, `board.c` `ring_led_color`, with the stock `led_mute_ring_config.json`
as its brightness table), with SELinux enforcing. The signed OTA push path was exercised on it too:
`boot.sh` prefers the update under `/data/local/hassmic/ota/`, and `ota/tries` goes from 1 to 0
once the daemon stays up a minute. One unit is a first data point, not a release: there is no
guided setup and the rollback has not been tried. Everything else in this directory was read on
the unit over adb, read-only; [`PORTING_NOTES.md`](PORTING_NOTES.md) maps which file shows what,
and `evidence/` holds the raw captures.

- **Storage**: NAND with UBI volumes, no eMMC and no GPT (`evidence/storage.txt`,
  `evidence/mtd.txt`): `uboot_a`/`uboot_b`, `boot_a`/`boot_b`, `system_a`/`system_b`,
  `tee1`/`tee2`, `misc`, `persist`, `cache`, `userdata`, plus the naming volumes
  `brhgptlk_0..3`/`reserve_0..3`. `/system` is squashfs, read-only, on `system_b`
  (`ubi0_10`); `/data` is `ubi0_12`, `/cache` `ubi0_11`, `/persist` `ubi0_5`.
- **Software**: the same Fire OS build as the Echo 4 (`laser`) and the Echo Dot 5
  (`cannoli`). The Alexa client is `puffin` (`/system/bin/PuffinApp`), Bluetooth is
  `/dev/stpbt` with `btmanagerd`, Wi-Fi is `wlan_mt76x3_sdio` (MT7663).
  `libmixerAPI.so` and `libpryon.so` are byte-identical to laser's and cannoli's;
  `libasp.so`, `bin/mixer` and `bin/PuffinApp` are *not* laser's (`probe.md5`,
  `evidence/bins.txt`).
- **Audio**: card 0 `mtsndcard` (`DLM`, `DL2`, `DL3`, `DL6` playback; `UL1`…`UL10`,
  `HOSTLESS_VA`, `HOSTLESS_PLAYBACK`) and card 1 `sndvoicedspcard` (the voice DSP). The
  amplifier is a TI TAS5805M on i2c `0-002c`; the microphones go through a TI
  TLV320ADC5140 on i2c `2-004c` (`evidence/audio.txt`). The volume curve is measured
  (`volcurve.c` `board_vol_brownie`, through the speaker): the stock output chain compresses
  above about mixer volume 50, so volumes 80 to 100 are within 1.2 dB of each other.
- **LEDs**: 12, on one TI LP5036 at i2c `0-0031`, `lp5036:ledmod_0..11`. There is no second
  chip (`0-0030` is absent) and no `ledhven` supply switch (`evidence/leds.txt`,
  `evidence/ledhven.txt`). ledcontroller draws text animations of 12 pixels
  (`/system/etc/led-resources`, 206 files, 30 `volume_step` animations,
  `evidence/fs.txt`); brightness is a PWM (`/sys/class/pwm/pwmchip0/pwm6`), which stock's
  ledcontroller owns.
- **Sensors**: a TSL2572 light sensor on i2c `2-0039` (IIO `iio:device1`,
  `calibrated_lux`) and the SoC temperature zone `mtktscpu` (`evidence/thermal.txt`).
- **Inputs**: `gpio-keys` (volume down, volume up, action button; event3) and the
  `gpio-privacy` driver (latch state on `gpio-privacy-state`, button on
  `gpio-privacy-button`; `evidence/input_caps.txt`). The device tree's
  `enable-gpio-toggle-duration` is 50 ms here, not laser's 2 ms.
- **No Thread or Zigbee radio**: no `/dev/gp`, no `/system/bin/ot-rcp`, and no
  `otservice`/`connthreadsvc`/`zigbeeservice` (`evidence/bt.txt`,
  `evidence/services_defined.txt`). `board.c` has `radio_rcp = NULL`; there is no
  `THREAD := 1` and no `KMOD_RADIO`.
- **Wi-Fi motion**: works. The same `wlan_mt76x3_sdio` driver as laser's on the same kernel
  (`4.9.77+`, module versions; `evidence/modules.txt`), so the module is built the same way
  (`device.mk`); on the unit it loaded and hooked the receive path (`hassmic_rcpi4m:
  nicRxProcessDataPacket+0x6c (call to nicRxFillRFB) hooked in wlan_mt76x3_sdio`) and the
  sensor follows the levels in `/proc/hassmic_rcpi4m`. One build deviation: the unit's config
  has `CC_STACKPROTECTOR_STRONG`, which the module's gcc 4.8 cannot compile — `kconfig` says
  where and why it is off, and that vermagic and the symbol CRCs do not change.
- **Firmware image**: no brownie OTA file has been identified or published yet. The unit's
  `ro.build.version.incremental` is `0013323246980` (the same build as laser's and
  cannoli's), but `FIRMWARE_FILE`/`FIRMWARE_SHA256` are deliberately empty — see
  `PORTING_NOTES.md`.

## What is in this directory

| File | What it is |
|---|---|
| `device.conf` | identity, stock services, daemon user/groups and install class for the PC and on-device scripts |
| `device.mk` | build settings: ARM32 bionic API 24, mixer + Pryon, stock libraries, Wi-Fi motion module |
| `board.c` | the daemon's hardware constants: inputs, Bluetooth, wake word, sensors, LEDs, calls |
| `hassmic.rc` | init services and the trigger that starts the satellite |
| `sepolicy.rules` | the policy rules the system image is patched with |
| `prepare.sh` | the boot-time overlay and rollback, as laser's and cannoli's |
| `kconfig`, `Module.symvers`, `probe.md5`, `stubs/` | kernel config, module CRCs, stock-file checksums, link stand-ins |
| `evidence/` | the read-only adb captures every value above comes from |

## Wake words

The firmware ships "Alexa" only (`/system/local/models/keyword/en-US/ALEXA`, the model `board.c`
starts with). More come from Amazon through the settings page's "Download from Amazon", which
needs the Echo registered to an Amazon account, as on the Dot 3 ([devices/donut/README.md](../donut/README.md)).

**"Echo" without Amazon.** The Echo Show 5's firmware image (`checkers`, Fire OS 6574.1: the file
[`docs/re-checkers.md`](../../docs/re-checkers.md) names) carries an "Echo" model set that loads in
this firmware's own Pryon engine. It is a set of the kind a firmware image carries, not the kind
Amazon downloads to a registered Echo. What was tried (2026-12-06, on a second unit):

- **It loads.** With this firmware's `libpryon.so`, under qemu and on the Echo itself
  (`pryon_test -x`, no audio device involved). Of the speech corpus's 110 clips of "Echo" by four
  American voices (`testdata/corpus/en-us-*`), 109 are accepted (scores 0.82 to 0.89 against a
  threshold of 0.817). Of 68 "Alexa" clips and 95 commands without a wake word, none is.
- **The satellite lists it.** Installed by hand under
  `/data/local/hassmic/models/echo-en-US/`, the started satellite logs
  `wake word: echo-en-US "Echo" (en)` beside "Alexa", and Home Assistant's wake word select
  offers both.
- **Not yet**: a person saying "Echo" to the installed satellite, its reach in a room and false
  wakes. The set's `playback` model is not loaded by the satellite (only the "pryon" decoder of
  a set is).

Nothing of the model is in this repository: it is Amazon's, and everyone who wants it takes it
off the Show 5's image themselves. There, `/local/models/keyword/en-US/ECHO` is the folder (28
files, 7.9 MB; `pryon.manifest` has sha256
`9fbe6e2e9df5d9e743d34bcf83fd4e1c899ee141e248f8acc13e7b6b2bef90c0`). That image is a zip with a
block-based system, which `tools/payload_dump.py` is not for: `tools/sdat2img.py` makes its
`system.img`, and `debugfs -R "rdump /local/models/keyword/en-US/ECHO <folder>"` takes the set
out. Then, as install step 5 of the Dot 3's page:

```sh
adb shell mkdir -p /data/local/hassmic/models
adb push <ECHO folder> /data/local/hassmic/models/echo-en-US
adb shell "chown -R puffin:root /data/local/hassmic/models/echo-en-US; chmod -R a+rX,go-w /data/local/hassmic/models/echo-en-US"
adb shell "stop hassmic; sleep 2; start hassmic"    # or a reboot
```

The folder's name is the wake word's name in Home Assistant (`<keyword>-<language>`); pick
"Echo" in the wake word select and the satellite switches at once.

## Install

**No guided setup: the install is manual, and it writes `system_b` alone.** It is the same way
in as the Echo 4 (`laser`) — [Firebreak](https://github.com/bboe/firebreak)'s preloader window,
with U-Boot's FIT check falling to CVE-2026-46728 — on a unit already opened for USB, and it was
done on one Echo Dot 4 by hand:

- **Image**: built offline with this port's files and the patched policy baked into a copy of
  the unit's own system partition (squashfs in the UBI volume `system_b`, read off the Echo as
  root). The stock firmware it was copied from is pinned now — `update-kindle-brownie_mt8512_nand-
  NS6575_user_8349_0013323246980.bin`, sha256 `8e928cc7…d59f5` — and `scripts/probe.sh brownie`
  checks a unit's stock files against it (`PORTING_NOTES.md`, "Firmware").
- **Cut into pieces**: `system_b` is one squashfs in UBI, not eMMC, so it is cut into pieces no
  larger than the partition allows (31457280 bytes). Each piece declares the whole image's size,
  which is what UBI's map needs here — reading them as sparse `RAW`/`FILL` will not do — and
  every piece is checked against its sha256 before it is written; the first mismatch stops the
  install.
- **The window**: the unit is caught in the preloader, the pieces go to `system_b`, and the Echo
  boots from slot B. Slot A, `uboot_a`/`uboot_b`, `tee1`/`tee2`, `misc`, `persist` and
  `userdata` are not written: the stock slot stays as the fallback.
- **The way back to slot A** was shown by HuskerMinion in
  [bboe/firebreak#211](https://github.com/bboe/firebreak/issues/211): the preloader window and
  `misc_image("a")`. Not tried here.
- **Serial console**: the same thread documents UART **J6**, three pads (GND, a 60 Hz pulse, TX)
  at **921600 8N1, 1.8 V, TX only**, which shows the preloader and U-Boot. **The TM91 pads are
  12 V**; a board died there.

**Updates**: a bundle dropped under `/data/local/hassmic/ota/` is verified and started from there
by `boot.sh`; that is the path tried here. A copy the Echo promotes into the image itself (a
`factory` copy) is refused while the image's `/init.hassmic.rc` differs from the bundle's, and
`sysinstall.sh` says so ("The boot integration changed: flash a matching firmware image
first"). The unit's first image was patched by hand (it kept adb over TCP, the repo's `hassmic.rc`
does not) and hit exactly that, which is the check doing its job. The image flashed since
(`bundle-v9`) carries the repository's `hassmic.rc` and `prepare.sh`, so the bundle and the image
are the same integration and the promotion is accepted: on the unit,
`sysinstall.sh factory /data/local/hassmic/ota/current` answers
`factory copy is 2026.12.05.030908+411cf46`. adb over TCP is still there: it comes back from
`lockdown.sh` reading `ADB_WIFI=1` in `/data/local/hassmic/hassmic.conf`, not from the rc.

Do not adapt laser's eMMC steps: brownie has no eMMC, no `system_a` ext4 image and no
`firebreak unlock --device laser` equivalent.

## Build

With the Android NDK r21e in `toolchain/android-ndk-r21e` and the stock libraries unpacked
into `firmware/brownie/rootfs/system/lib`:

```sh
make DEVICE=brownie          # ARM binaries into build/brownie/
make DEVICE=brownie STUBS=1  # the same, without firmware: stand-ins from stubs/*.syms
```

Both work in this checkout (NDK r21e, `arm-eabi-4.8` and `linux-4.9.77` are in `toolchain/`):
`make DEVICE=brownie STUBS=1 all` leaves `build/brownie/hassmic` (3235740 B) and
`build/brownie/hassmic_rcpi4m.ko` (129656 B) whose vermagic is the unit's own (`4.9.77+ SMP
preempt mod_unload modversions ARMv7 p2v8`) — that is what makes Wi-Fi motion load. The
non-stub link still wants `firmware/brownie/rootfs/system/lib`, which is not here. The PC build:

```sh
make host DEVICE=brownie     # build/hassmic-host with brownie's board.c
```

`kconfig` turns `CC_STACKPROTECTOR_STRONG` off for the module only: the unit's config has it,
arm-eabi-gcc 4.8 has no such option, and vermagic and the symbol CRCs do not change.
