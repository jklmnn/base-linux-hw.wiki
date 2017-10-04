|Week| TODO|
|-|-|
|1|gather requirements, needed interfaces, available drivers, which entrypoint for development should be used (base-linux or base-linux-hw from scratch)|
|2|build linux image in genode from port, use this image as hypervisor/boot image, run Genode ontop of this image (with base-linux)|
|3|verify that Genode is running on a bare Linux kernel, evaluate the running system, what drivers/interfaces are working, get debug output, verify that the timer is working|
|4|evaluate implementation details of the IO_PORT service, add a dummy io port implementation to base-linux|
|5|implement an io port interface for Linux based on the dummy, see how inb and outb can be implemented, implement them|
|6|check working state of inb and outb, create test driver for an available device (as simple as possible, see [PIT](https://en.wikipedia.org/wiki/Programmable_Interval_Timer))|
|7|evaluate Linux kernel mechanisms to get a file descriptor on a physical memory block, choose the best suited mechanism to use with the IO_MEM service|
|8|implement the Linux backend for the IO_MEM service, the io memory session is already available in base-linux|
|9|evaluate the working state of memory mapped io, test the vesa framebuffer driver, if uefi with a known address is available, also test the boot framebuffer driver|
|10|evaluate interrupts on Linux, especially how to acquire an unmapped/shared interrupt|
|11|evaluate if and how Linux' shared irqs can be used in Genode, implement an irq session in base-linux|
|12|verify interrupts with a simple test driver, e.g. initializing a device and waiting for its first interrupt|
|13|check the given hardware for iummu support, if possible/necessary evaluate Linux' iommu mechanisms, evaluate how physical memory is allocated with/without iommu|
|14|evaluate how the Linux dma mechanisms can interface with the RM session, create an rm session component without iommu support (if available it should be possible to disable it)|
|15|evaluate how iommu support can be added to the RM session, if feasible add it|
|16|find a feasible example driver to test DMA support, if this is not possible create a stripped down/non-functional driver to test|
|17|evaluate how exactly PCI devices are managed in Linux (platform_device?), evaluate how this could be mapped to Genodes platform driver|
|18|implement a mapping of Linux and Genodes platform drivers (if possible), test by reading out PCI device IDs, configuration data|
|19|test with a PCI device driver (i915?), verify working state|
|20|evaluate minimized Linux kernel, build a minimized example|
|21|test minimized kernel with known working drivers, adapt kconfig to add missing interfaces|
|22||
|23||
|24||
|25||
|26||