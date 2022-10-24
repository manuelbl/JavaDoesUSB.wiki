The overall class structure is shown in the diagram below. The `USB` class creates a singleton instance of `USBDeviceRegistry`. The device registry implementations are responsible for enumerating the USB devices, monitoring connected and disconnected devices and creating new `USBDevice` instances.

For each supported operating system, a subclass of `USBDeviceRegistry` exists. They contain operating system specific code and can only be created on the appropriate operating system as they bind to native functions. The `USBDeviceRegistry` class contains the code common to the three registry implementations.

The device registry instance creates instances of `USBDevice`. They will create instances of operating system specific class of the same operating system. `USBDeviceImpl` contains the code common to the three USB device implementations.  `USBDevice` is the public interface exposed to the library users.

<img src="https://raw.githubusercontent.com/wiki/manuelbl/JavaDoesUSB/images/class-diagram.svg?sanitize=true" alt="Class Diagram">



# `USBDeviceRegistry`

The single `USBDeviceRegistry` instance manages a global list of all connected USB devices. It initially enumerates all connected devices. It then monitors devices being connected and disconnected and updates the list accordingly.

All the work is done in a background thread. After the initial enumeration, the background thread is mainly waiting for the next event, triggered by connecting or disconnecting a USB device. The waiting mechanism is operating system specific. The background thread also runs the registered notification handlers.

During the initial enumeration, the triggering code has to wait until the background process has started and completed the enumeration. To synchronize these activities, a `Condition` is used.

Most of the registry code is in operating system specific subclasses as it mainly uses native APIs and they considerably differ between operating systems.


# `USBDevice`

The implementations of `USBDevice` are mostly operating system specific as well. Most code can be found in the specific subclasses. The intermediate class `USBDeviceImpl` contains the common code, mainly related to descriptive information about the devices and its interfaces and endpoints.
