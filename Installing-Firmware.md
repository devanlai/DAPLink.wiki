# ST Nucleo boards
ST Nucleo boards are the current preferred development platform for DAPLink with WebUSB because they are cheap and highly available. Currently, the only Nucleo board with a pre-compiled flash algorithm is the [Nucleo F103RB](http://www.st.com/en/evaluation-tools/nucleo-f103rb.html) board.

There are two different DAPLink targets that support ST Nucleo boards:
## stm32f103xb_nucleo_f103rb_if
This target is meant to be used with the standard DAPLink mass-storage bootloader (`stm32f103xb_nucleo_bl`). It can either be flashed directly with the bootloader in a single step, or it can be loaded via drag'n'drop once the bootloader has been flashed.

Note: Flashing this target requires erasing the existing STLink/V2-1 firmware. If later you want to restore the original STLink/V2-1 firmware, you will need to make a backup copy of the bootloader before flashing the board.

If you're looking to actively develop DAPLink WebUSB firmware and/or you don't mind losing the original STLink/V2-1 firmware, use this target.

## stm32f103xb_native_nucleo_f103rb_if
This target uses the STLink/V2-1's protected bootloader that normally handles official firmware updates. It can be uploaded by modifying the official [STLink updater](http://www.st.com/en/embedded-software/stsw-link007.html) to deliver our firmware instead. This keeps the bootloader intact and allows for later using the STLink updater to re-install the official STLink/V2-1 firmware.

If you're looking to try out the DAPLink WebUSB firmware, but don't plan to do active firmware development, choose this target.