The API design was heavily influenced by the [WebUSB Javascript API](https://wicg.github.io/webusb/) proposed by Google and implemented in Chrome.


# `USB` as the entry point

The single entry point is the class [`USB`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USB.html). It lists all connected device, gets a specific device and provides notifications about connected and disconnected classes. The direct or indirect result of all methods is a [`USBDevice`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USBDevice.html) instance.

All methods of [`USB`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USB.html) are static.

```java
for (var device : USB.getAllDevices()) {
    System.out.println(device);
}
```

```java
USB.setOnDeviceConnected((device) -> System.out.println("Connected: " + device.toString()));
```


# `USBDevice` for all USB operations

[`USBDevice`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USBDevice.html) instance provide all the method to communicate with a USB device.

Even though there are separate classes for USB interfaces and USB endpoints, they are only used to query information about them. The methods for claiming and releasing interfaces as well as for communication with endpoints are part of the [`USBDevice`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USBDevice.html) class.

```java
device.open();
device.claimInterface(0);

device.transferOut(1, data);

var newData = device.transferIn(2);

device.close();
```

This approach simplifies working with USB devices.

Any [`USB`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USB.html) method will always return the same [`USBDevice`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USBDevice.html) instance for a connected USB device. This is applies as long as the device remains connected. If it is unplugged and plugged in again, a new instance will be created and the old one – if retained to despite the device being disconnected – will no longer work.


## Lifecycle of `USBDevice` instances

Instances of [`USBDevice`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USBDevice.html) are created when a USB device is plugged in, and all related resources are released when the device is disconnected. Additionally, when the [`USB`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USB.html) class is accessed for the first time, instances are created for the already plugged in USB devices.

Thus the lifecycle is managed automatically in the background, independent of the code using this library. For this reason, [`USBDevice`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USBDevice.html) does not implement `Closeable`.

In order to communicate with the USB device, it must be opened, and when it is no longer used, it must be closed. This can be done multiple times with the same [`USBDevice`](https://javadoc.io/doc/net.codecrete.usb/java-does-usb/latest/net.codecrete.usb/net/codecrete/usb/USBDevice.html) instance. The device does not need to be opened in order to get information such as the USB interfaces and their details, the endpoints and their details.

Before communicating with a specific endpoint, the endpoint's interface must be claimed. After use, it should be released. Closing the device will release all interfaces.

So the typical order is:

```java
device.open();
device.claimInterface(0);

// communicate with endpoints...

device.releaseInterface(0); // optional
device.close();
```

The effect of opening the device and claiming an interface differs slightly between operating systems. One or the other will establish exclusive access to the USB device or to the USB interface and prevent other applications from opening the same device and/or claiming the same interface.


# Endpoint number vs endpoint address

The USB standard uses a single byte to refer to an endpoint. The most significant bit of the byte indicates the direction of the communication:

| Direction | Official Term | Bit (MSB) |
| --- | --- | --- |
| Host to device | OUT | Not set |
| Device to host | IN  | Set     |

This byte with the direction bit is usually called an *endpoint address*, while the *endpoint number* is the same number without the direction bit.

| Endpoint Number | Direction | Endpoint Address |
| --- | --- | --- |
| 1 | OUT | 0x01 |
| 1 | IN  | 0x81 |
| 2 | OUT | 0x02 |
| 2 | IN  | 0x82 |

Endpoint 0 is always the device's control endpoint. The endpoint address is always 0x00, even for control requests with DATA IN phase.

A pair of endpoints with the same endpoint number but different direction do not need to be related in a way. They can have different transfer type and serve to entirely different purposes.

This library always uses the endpoint number and a direction, and not the endpoint address. The direction is usually specified by the method, e.g. [`transferIn(int)`](https://javadoc.io/static/net.codecrete.usb/java-does-usb/0.4.0/net.codecrete.usb/net/codecrete/usb/USBDevice.html#transferIn(int)), sometimes as an argument, e.g. [`clearHalt(USBDirection,int)`](https://javadoc.io/static/net.codecrete.usb/java-does-usb/0.4.0/net.codecrete.usb/net/codecrete/usb/USBDevice.html#clearHalt(net.codecrete.usb.USBDirection,int))


# Integer data types

The public interface of this library uses the type `int` for all integer types, even if the valid range for a particular method or data structure would fit into a 8-bit byte or a 16-bit short.

This choice simplifies the use of the library, in particular since the 8-bit and 16-bit values in the USB standard are always unsigned types while `byte` and `short` in Java are signed types.

Using `int`, the library takes care of the required conversion from an to `byte` and `short`. In particular converting from `byte` or `short` to `int` is tricky if the value is supposed to be unsigned.
