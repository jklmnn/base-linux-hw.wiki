|              | Timer | IO_PORT | IO_MEM | IRQ | Platform | P(IO_PORT) | P(IO_MEM) | P(IRQ) |
|:------------:|:-----:|:-------:|:------:|:---:|:--------:|:----------:|:---------:|:------:|
| platform_drv |       |    x    |        |     |          |            |           |        |
|   acpi_drv   |       |         |    x   |     |          |            |           |        |
|  fb_boot_drv |   x   |         |    x   |     |          |            |           |        |
|    rtc_drv   |       |    x    |        |     |          |            |           |        |
|    usb_drv   |   x   |         |        |     |     x    |      x     |     x     |    x   |
|   intel_fb   |   x   |         |    x   |     |     x    |      x     |     x     |        |
|   ahci_drv   |   x   |         |    x   |     |     x    |      x     |     x     |    x   |
|    fb_drv    |   x   |    x    |    x   |     |     x    |      x     |           |        |
|    nic_drv   |   x   |         |        |     |     x    |      x     |     x     |    x   |

Note: The platform driver itself only needs the IO_PORT session. But it requires a Rom provided by acpi_drv which needs an IO_MEM session. To enable platform functionality, IO_MEM is required to work unless there is a config available that doesn't depend on acpi_drv.