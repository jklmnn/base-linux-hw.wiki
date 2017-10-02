|Week| TODO|
|-|-|
|1|gather requirements, needed interfaces, available drivers, which entrypoint for development should be used (base-linux or base-linux-hw from scratch)|
|2|build linux image in genode from port, use this image as hypervisor/boot image, run genode ontop of this image (with base-linux)|
|3|verify that genode is running on a bare linux kernel, evaluate the running system, what drivers/interfaces are working, get debug output|
|4|evaluate implementation details of the IO_PORT service, add a dummy io port implementation to base-linux|
|5|implement an io port interface for linux based on the dummy, see how inb and outb can be implemented, implement them|
|6|check working state of inb and outb, create test driver for a available device (as simple as possible, see [PIT](https://en.wikipedia.org/wiki/Programmable_Interval_Timer))|
|7||
|8||
|9||
|10||
|11||
|12||
|13||
|14||
|15||
|16||
|17||
|18||
|19||
|20||
|21||
|22||
|23||
|24||
|25||
|26||