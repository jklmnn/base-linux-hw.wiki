|              | Timer | IO_PORT | IO_MEM | IRQ | Platform | P(IO_PORT) | P(IO_MEM) | P(IRQ) |
|:------------:|:-----:|:-------:|:------:|:---:|:--------:|:----------:|:---------:|:------:|
| platform_drv |       |    x    |        |     |          |            |           |        |
|   acpi_drv   |       |         |    x   |     |          |            |           |        |
|  fb_boot_drv |   x   |         |    x   |     |          |            |           |        |
|    rtc_drv   |       |    x    |        |     |          |            |           |        |
|    usb_drv   |   x   |         |        |     |     x    |      x     |     x     |    x   |
|   intel_fb   |   x   |         |    x   |     |     x    |      x     |     x     |    x   |
|   ahci_drv   |   x   |         |    x   |     |     x    |      x     |     x     |    x   |
|    fb_drv    |   x   |    x    |    x   |     |     x    |      x     |           |        |
|    nic_drv   |   x   |         |        |     |     x    |      x     |     x     |    x   |
|   audio_drv  |   x   |         |        |     |     x    |      x     |     x     |    x   |
|    ps2_drv   |       |    x    |        |     |     x    |      x     |           |    x   |