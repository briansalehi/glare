# Blinkenlights

One LED per stage, each driven a different way. The project starts with the Linux LED subsystem and no code, and ends with drivers written from scratch, a block device, a network hook, U-Boot, and a patch ready for upstream. In the end every LED on the board shows something different, and each one was driven through a different kernel subsystem.

Each stage lists its goal, what it teaches, the upstream code to read first, and when it is done. Read the upstream driver before writing your own, then compare the two.

## Hardware

| Part | Used in |
|---|---|
| Raspberry Pi 4 | All stages. Prefer it over the Pi 5, whose GPIO sits behind the RP1 chip and makes stage 13 much harder. |
| 13 LEDs and 330 Ω resistors | One per stage |
| 2 push buttons | Stages 5 and 6 |
| MCP23017 I2C GPIO expander | Stage 8 |
| PCA9632 or PCA9685 I2C LED driver | Stage 8, alternative |
| 74HC595 shift register | Stage 9 |
| USB to serial adapter (3.3 V) | Console for U-Boot and kernel crashes |
| Breadboard and jumper wires | Everything |

## Stage 0: Toolchain and a kernel you built

Goal: boot the Pi on a kernel you compiled, and load an out-of-tree module.

- Cross-compile the Raspberry Pi kernel tree, install it, and boot it.
- Write an out-of-tree module Makefile (`obj-m`, `make -C $KDIR M=$PWD`).
- Get a serial console working. You will need it when a driver crashes the kernel.
- Learn `printk` levels, `dmesg -w`, dynamic debug (`pr_debug` with `/sys/kernel/debug/dynamic_debug/control`), and device tree overlays (`dtoverlay`).

Read: `Documentation/kbuild/modules.rst`, `Documentation/admin-guide/dynamic-debug-howto.rst`.

Done when: a hello-world module loads and unloads on your own kernel, and its messages show on the serial console.

## Stage 1: LED subsystem, no code (LED 1)

Goal: drive an LED using only a device tree overlay and sysfs.

- Describe the LED with the `gpio-leds` binding in an overlay.
- Control it through `/sys/class/leds/<name>/brightness`.
- Try every trigger: `timer`, `heartbeat`, `netdev`, `cpu`, `mmc0`, `default-on`, `panic`. Read `/sys/class/leds/<name>/trigger` to list them.

Read: `Documentation/leds/leds-class.rst`, `Documentation/devicetree/bindings/leds/leds-gpio.yaml`, `drivers/leds/leds-gpio.c`.

Done when: you can explain how the overlay leads to `leds-gpio` probing and creating the sysfs entry.

## Stage 2: Your first platform driver (LED 2)

Goal: a platform driver matched by a device tree `compatible` string that blinks an LED with a kernel timer.

- Platform bus, `of_match_table`, `probe` and `remove`.
- GPIO consumer API: `devm_gpiod_get`, `gpiod_set_value`.
- Managed resources (`devm_*`) and why they simplify error paths.
- Timers: `timer_list`, then `hrtimer`. Compare their precision.

Read: `Documentation/driver-api/driver-model/platform.rst`, `Documentation/driver-api/gpio/consumer.rst`, `Documentation/timers/hrtimers.rst`.

Done when: the LED blinks at a rate set by a module parameter, and unloading the module leaves nothing behind.

## Stage 3: Register with the LED class (LED 3)

Goal: turn the stage 2 driver into a real LED class driver, so every existing trigger works with it.

- `struct led_classdev`, `devm_led_classdev_register`.
- `brightness_set` versus `brightness_set_blocking`: which contexts may sleep.
- `blink_set` for hardware-assisted blinking.

Read: `include/linux/leds.h`, `drivers/leds/leds-gpio.c` again, now line by line.

Done when: `echo heartbeat > /sys/class/leds/led3/trigger` works on your driver with no extra code.

## Stage 4: A custom trigger from key presses (LED 4)

Goal: write your own LED trigger that fires on keyboard input.

- `led_trigger_register`, `led_trigger_event`.
- The input subsystem from the consumer side: `input_register_handler`, `input_event` filtering.
- Atomic context: input events can arrive in interrupt context.

Read: `drivers/leds/trigger/ledtrig-timer.c`, `drivers/leds/trigger/ledtrig-heartbeat.c`, `Documentation/input/input-programming.rst`.

Done when: any LED that selects your trigger toggles on each key press of a USB keyboard.

## Stage 5: Button interrupt (LED 5)

Goal: a GPIO button whose interrupt toggles an LED.

- `gpiod_to_irq`, `devm_request_threaded_irq`, edge triggers.
- Debouncing: `gpiod_set_debounce` where supported, otherwise a delayed work item.
- Top half and bottom half: hard IRQ, threaded IRQ, workqueue. Know which may sleep.
- Then replace your driver with the upstream `gpio-keys` plus your stage 4 trigger, and compare.

Read: `Documentation/core-api/genericirq.rst`, `Documentation/core-api/workqueue.rst`, `drivers/input/keyboard/gpio_keys.c`.

Done when: fast presses toggle exactly once each, and `/proc/interrupts` shows your IRQ counting.

## Stage 6: Character device (LED 6)

Goal: control an LED from user space through `/dev/led6`, and report button presses back.

- `misc_register` first, then a full `cdev` with a dynamic major number.
- `file_operations`: `read`, `write`, `unlocked_ioctl`, `poll`.
- `copy_to_user`, `copy_from_user`, defining ioctl numbers with `_IOW` and `_IOR`.
- Locking with a mutex, a wait queue for blocking reads, `poll` for `select` and `epoll`.
- A small user-space C program that sets blink patterns by ioctl and waits for button events with `poll`.

Read: `Documentation/driver-api/ioctl.rst`, `Documentation/userspace-api/ioctl/ioctl-number.rst`, Linux Device Drivers 3rd edition chapters 3 and 6 (old APIs, still valid concepts).

Done when: two processes can use the device at once without races, and the program blocks until a button press.

## Stage 7: sysfs attributes (LED 6, continued)

Goal: add custom sysfs attributes to the stage 6 driver, such as `pattern` and `period_ms`.

- `DEVICE_ATTR_RW`, attribute groups, `sysfs_emit`.
- When to use sysfs (one value per file) and when to use ioctl.

Read: `Documentation/filesystems/sysfs.rst`.

Done when: the same LED can be driven by either interface and both stay consistent.

## Stage 8: I2C client driver (LED 7)

Goal: drive an LED through an MCP23017 GPIO expander, or a PCA9632 LED driver, with a driver you wrote.

- I2C client drivers: `i2c_driver`, `probe`, device tree matching on the I2C bus.
- `regmap` with `regmap_init_i2c`: register caching and access in one API.
- Register each output as an LED class device.
- Debug with `i2cdetect`, `i2cget`, `i2cset`, and a logic analyzer if you have one.
- Compare your driver with the upstream one.

Read: `Documentation/i2c/writing-clients.rst`, `drivers/gpio/gpio-mcp23s08.c` or `drivers/leds/leds-pca963x.c`, `include/linux/regmap.h`.

Done when: your driver probes from the device tree and the LED works with every trigger.

## Stage 9: SPI and a GPIO provider (LED 8)

Goal: drive a 74HC595 shift register over SPI and expose its outputs as GPIO lines.

- SPI client drivers: `spi_driver`, `spi_write`, `spi_sync`.
- The provider side of gpiolib: `struct gpio_chip`, `devm_gpiochip_add_data`.
- Then point the upstream `gpio-leds` at your GPIO lines with an overlay. Your driver provides the GPIOs and the LED subsystem consumes them.

Read: `Documentation/spi/spi-summary.rst`, `Documentation/driver-api/gpio/driver.rst`, `drivers/gpio/gpio-74x164.c`.

Done when: `gpioinfo` lists your chip and the stage 1 overlay drives an LED through it.

## Stage 10: PWM brightness (LED 9)

Goal: dim an LED, not only switch it.

- Use the upstream `leds-pwm` first with the Pi's hardware PWM.
- Then write a PWM consumer driver: `devm_pwm_get`, `pwm_apply_might_sleep`.
- Map LED brightness to duty cycle, and add a fade effect.

Read: `Documentation/driver-api/pwm.rst`, `drivers/leds/leds-pwm.c`.

Done when: brightness 0 to 255 fades smoothly, with no flicker.

## Stage 11: Network activity (LED 10)

Goal: blink on network traffic without the built-in `netdev` trigger.

- Read `ledtrig-netdev.c` to see how it polls interface statistics.
- Build your own with a netfilter hook (`nf_register_net_hook`) that blinks on every packet matching a port.
- Rate-limit the blinking so heavy traffic does not keep the LED on.
- Optionally, listen for interface up and down with `register_netdevice_notifier`.

Read: `drivers/leds/trigger/ledtrig-netdev.c`, `include/linux/netfilter.h`.

Done when: `ping` blinks the LED, and an SSH session to a different port does not.

## Stage 12: Block device activity (LED 11)

Goal: write a small RAM disk block driver whose LED blinks on each I/O request.

- `blk-mq`: `blk_mq_alloc_tag_set`, `queue_rq`, `blk_mq_end_request`.
- `gendisk`, `add_disk`, sectors and segments.
- Compare with the upstream RAM disk `brd`.
- Different LED patterns for reads and writes.

Read: `drivers/block/brd.c`, `Documentation/block/blk-mq.rst`.

Done when: `mkfs.ext4` and `mount` work on your device and the LED shows the traffic.

## Stage 13: GPIO from scratch, no gpiolib (LED 12)

Goal: drive an LED by writing the BCM2711 GPIO registers directly from a driver.

- `devm_platform_ioremap_resource`, `readl`, `writel`, memory barriers.
- The GPFSEL, GPSET, and GPCLR registers from the BCM2711 datasheet.
- Why this conflicts with the pin controller, and why real drivers go through pinctrl and gpiolib.

Read: the BCM2711 ARM Peripherals datasheet, chapter General Purpose I/O. `drivers/pinctrl/bcm/pinctrl-bcm2835.c`.

Done when: the LED toggles, and you can explain what the GPIO and pinctrl subsystems would have done for you.

## Stage 14: Boot-stage indicator with U-Boot (LED 13)

Goal: show the boot stage on an LED, from the bootloader to the kernel.

- Build U-Boot for the Pi and boot through it.
- Turn the LED on with the U-Boot `gpio` or `led` command in the boot script.
- Hand over to the kernel, which takes the LED with a `default-on` or `heartbeat` trigger.
- Result: off means the board is dead, on means U-Boot is running, heartbeat means the kernel is up.

Read: U-Boot `doc/` for the Raspberry Pi board and the `gpio` and `led` commands.

Done when: the LED pattern tells you where a failed boot stopped.

## Stage 15: One image with Buildroot, then Yocto

Goal: build an image that contains every module and overlay from this project.

- Buildroot first: an external tree (`BR2_EXTERNAL`) with a package for each module.
- Then Yocto: a layer with a recipe per module (`module` class) and the overlays.
- Kernel configuration fragments for the options your drivers need.

Done when: a fresh SD card boots and all LEDs work with no manual steps.

## Stage 16: Toward upstream

Goal: make one driver good enough to submit.

- Run `scripts/checkpatch.pl --strict` until it is clean.
- Write the device tree binding in YAML and pass `make dt_binding_check`.
- Use `scripts/get_maintainer.pl` and send the patch with `git send-email`, first to yourself.
- Look for an LED or GPIO expander chip with no upstream driver. That is a real contribution.

Read: `Documentation/process/submitting-patches.rst`, `Documentation/process/coding-style.rst`, `Documentation/devicetree/bindings/writing-schema.rst`.

Done when: the patch passes every check and is ready for the mailing list.

## For the resume

When a stage group is done, one line on the resume can describe it, for example: "LED driver set for Raspberry Pi: platform, I2C, and SPI drivers on the Linux LED subsystem, custom triggers, IRQ handling, a character device, and a blk-mq RAM disk." Write it only for the stages you have finished, and link the repository.
