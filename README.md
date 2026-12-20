# Stuff to research on

- [protocol PDF](https://files.waveshare.com/wiki/LC29H(XX)-GPS-RTK-HAT/Quectel_LC29H(BS)_GNSS_Protocol_Specification_V1.0.pdf)
- [some more info](https://manuals.plus/ae/1005008988611057#google_vignette)
- gpsd (cgps / gpsmon): Install gpsd and gpsd-clients to run a background daemon and view live satellite/fix status in the terminal via cgps or gpsmon /dev/ttyUSB0.
- RTKLIB (str2str / rtkrcv): The command-line binaries in RTKLIB allow you to stream NTRIP corrections over the network to your LC29 rover or broadcast RTCM3 data from an LC29 base station without a GUI
- [how to connect guide rtk2go](http://rtk2go.com/how-to-connect/)
- [configuration tutorial](https://indystry.cc/how-to-use-lc29h-the-cheapest-gps-rtk-module/)
- [rtkbase](https://github.com/Stefal/rtkbase)

# LC29HBS

So the chip uses UART, but we can also use USB because the board has a ch340 on it. 

Right now, if we listen into the UART, with baudrate 115200, like using this command:

```
tio -b 115200 /dev/ttyUSB0
```

We'll get a lot of gibberish, but sometimes we also get something that looks like NMEA like:

```
$PAIR010,0,0,2449,398705*30
$PAIR010,0,1,2449,398705*31
$PAIR010,0,3,2449,398705*33
$PAIR010,0,2,2449,398705*32
```

So let's try to understand the protocol from the ground up (just the basics)

We seem to have a mixture of 2 protocol:

- NMEA (this is pretty common for GPS modules)
- RTCM 3.x. (this is a binary protocol, and it's also standardized)

Now, before we get into something like GNSS RTK, let's just try to understand how a typical GNSS receiver tends to expose its functionalities (because it's simpler and GNSS RTK builds on top of it)

# Typical GNSS receiver

So, let's talk about the NEO-6M specifically.

This chip is just a GNSS receiver, meaning that all it does is try to listen in the satellites, does some post processing, and send the result to us using UART.

We only care about how the protocol itself, not exactly how the receiver does this (for another time).

So, when we chime in to the neo-6m specifically, that is, if we use something like:

```
tio -b 9600 /dev/ttyUSB0
```
we get proper NMEA sentences, which can be decoded into GPS location data.

Now it seems like we can generalize this to say that most GNSS chips first of all, mostly uses UART, and secondly, has a "default mode" where it just constantly stream data in some protocol, where a listener can just listen without talking back to it.

Now we can actually configure the GNSS receiver further, using some other protocol specified by the manufacturer specifically. For the NEO-6M specifically, it can probably configure some stuff using UBLOX, which is probably the mechanism that betaflight uses to negotiate an increase in speed for the NEO-6M, or something like that. However, I conjecture that that protocol must be at 9600 baudrate, because, I don't think you can use a different baudrate for transmitting and receiving, and the GNSS module starts up in that default streaming mode.

So, it starts at 9600 baudrate, and it streams NMEA, however, it can receive both NMEA and UBX (U-Blox's protocol)

So, if we want to configure the NEO-6M after that default state, we can talk to it using UBX. But do we also get an acknowledgement? Yes, for like configuration commands, we get acknowledgements, but for information requests, the acknowledgement is just the received information.

Also, the received information can both be in NMEA and in UBX right? even though the default state for streaming is pure NMEA (if we don't talk to the receiver at all)

Now, when we're in the default state, we can just send info requests, and we will get it, or we could go further and request to change baudrate, or even protocols.

For example, although we won't get into the specifics, to change the baudrate, we probably send something like a request to change baudrate at 9600 baudrate, and then when we get an acknowledgement, both us and them know what baudrate to switch to.

Betaflight know how to change to different baudrates and stuff, I assume by just probing in secession and see what input makes sense? I guess it's something like this.

This means that in order to implement a GUI like ublox's software (we won't implement one, but just know how you'd do it), we would just need to be able to know how to parse UBX, NMEA, and have in mind what to send to get what data, and even configuring is just translating the parameters in the GUI to actual NMEA or UBX messages?

Now let's talk about specific software that can already handle some of the abstraction building. I assume since UBLOX iw very widely used, there will probably be libraries and also very general ways to interface with it without having to write NMEA or UBX messages directly right? Let's build up the abstraction step by step and see which abstraction level is very open source, general and common

So at the very bottom, we obviously have Linux which exposes the `/dev/ttyUSB0` or similar interfaces. That's as general as it gets.

One layer above that is the protocol parser, that is, the NMEA and UBX parsers. Now right now, there isn't a singular monopoly on UBX parsers, so it's kinda scattered (like, there isn't a `git` or an `ffmpeg` in the realm of NMEA or UBX parsers). So we'll just list a few:

- [pyubx2](https://github.com/semuconsulting/pyubx2)
- [pynmeagps](https://github.com/semuconsulting/pynmeagps.git)
- [pyrtcm](https://github.com/semuconsulting/pyrtcm)

On the user level, there are a few:

- [gpsd](https://gpsd.io) so this is like a very widely used Linux daemon for devices with GPS (it outputs data on a TCP port like 2947) it's also being used in Android and stuff which means it's very popular

So basically, if I want to use the GNSS data, and some boiler plate configuration on the fly for a project where I'm writing some code myself, I'll probably use something like `pyubx2`, or something similar (like, a protocol parser, and frame constructor). Now, for general applications where you don't want to even think about the GPS module, and just want GPS data, we could query from `gpsd`.

On that note, there's a few questions I still have about `gpsd`. So it seems like this `gpsd` is pretty general, and I assume it's the standard implementation for GPS for Android phones, and Linux devices that include a built in GPS module? Actually, this isn't quite right. On Android, I think when you're doing like app development, to get GPS data, you just query from some Android API

So that answers the question of how Android apps can use GPS, because, they can just talk directly to the Android API. Furthermore, if a browser requires GPS, since the browser is implemented for Android as well, it can also get access to GPS, and thus, the website would then be able to use GPS.

Now, on desktop on the other hand, it seems like GPS is a bit less common, so GPS integration seems to be a little less supported? Yes, it's less unified, however, websites on browsers can still request for GPS, I assume similar to how they request for Bluetooth (websites request to the browser, where the browser would then need to actually talk to the device specific API). Since bluetooth on desktop is a little bit more common, bluetooth on Linux for example is handled by the `bluez`, and most browsers like chrome and firefox knows how to talk to it (although, it seems like it's not really supported on Linux on most browsers due to security issues or something). Or actually, perhaps `bluez` can just convert, for example, a bluetooth device into a regular interface like `/dev/ttyUSB0` or an audio device, so integration would be quite smooth. Well, either way, I'm not sure whether most browsers even know how to use `gpsd` (or even whether it's secure enough to be allowed)

So actually it seems like the more common approach is to use something called GeoClue, which kinda knows what kind of GPS stuff is on the device? But I doubt this is automatic, because, a `tty` or communication device isn't immediately obvious that it's a GPS device (since it could be an Arduino, an air quality sensor, a 3d printer for all we know), thus, we perhaps would have to manually register our device is in fact a GPS module? But here's the problem. I don't think there's a particularly unique identifier, especially if the module uses a very common UART to USB chip like the CH340, which would mean the USB info like the device ID and vendor ID is going to be the same.

Well, actually, I think we specify to `gpsd`, and you can notify GeoClue that it can use `gpsd` as a source, or something like this.

Well anyway, I suppose we can research this tomorrow.


# Principles of RTK

So the very basics of RTK is that our base station acts as another point of reference, similar to a satellite, however, because it's closer to our rover, it allows us to get more precise positioning. Now, this begs many questions, which forces us to dive deeper into GPSS roles and protocol (but still not at the level where we have to deal with NTP timing stuff, and triangulation mathematics).

So in GNSS, there are 2 types of roles we have, we can either be a satellite (or similar data provider), or we could be a rover (a client who wants to know where it is). Now, first of all, if we assume that the time synchronization problem has been solved:

- how does a satellite know where it is at all time (if it gets this information from other satellites, shouldn't there be a hierarchy, such that there's a DAG, similar to NTP, otherwise, it might cause some sort of "echo chamber". If there is a hierarchy, how does the top guy know where it is?)
- given that satellites does know where it is at all times, and assume that we have derived the triangulation mathematics to estimate where our rover is, how can it handle so many request at once? I assume that the satellites just broadcast in order to reach that many clients (it's definitely not a request-response model), but what kind of message do you broadcast? Also, another reason I doubt that the GNSS satellites are request-response, because it makes it perhaps a bit less secure.
- is an RTK base station different from a traditional satellite? Or is it treated the same?
- what makes an RTK base station any different from a regular GNSS client? if the main difference is that it doesn't move, why can't a regular GNSS client act as an RTK base station?

So first of all, the satelite knows where it is because it still has a connection to the ground station, that is, the ground station can track the orbit of the satellite and estimate its position. Second, the satelite broadcast when it sent a broadcast message, and we receive it, check our clock, and then calculate distance based on the time (a GNSS receiver doesn't need a real time clock, nor internet to access NTP, so it's interesting how it can still maintain a clock, which is presumably referenced not from epoch but something else like startup or somethign)

Third, a GNSS satellite is different from an RTK base station. A satellite has ground control and other stuff that talks to it, however, an RTK base station doesn't have that. An RTK base station can know its position very accurately through surveying, or other methods such as averaging its GNSS fix for some period of time (but because it's fixed, we only need to determine it once, although, we would need to bootstrap it somehow). The base station can then observe the same GNSS data that our rover is seeing, and then correct the errors by comparing it against its true location (we treat the surveyed location as the true location). And these corrections will be sent either through some kind of channel, like radio (perhaps ELRS has support for that), internet, etc.

Ok, now, even if we don't know the GNSS location of our RTK base station exactly (because that would require some expensive surveying), if we just have an approximate location, we can threat that as a local reference point, and then base all of our rover position relative to that reference point in order to have accurate positioning, at least, locally right? (for example, a drone swarm just need local positioning to avoid collision)

# Basics of base station

Ok so for a regular GPS module, it just spits out either nmea or ublox which contains your coordinates and some other stuff. And if you just hook it up to a parser, or u center, what you'd be able to do is just configure the protocol parameters and also get your coordinates.

Now let's see what else a base station module gives you access to.

So first of all, if we just connect the base station (LC29HBS) to QGNSS, you would get your coordinates (and a lot more accurate than the neo-6m because it can connect to satellites from other countries too, and it is probably a lot more sensitive and stuff).

Now, what else do you get access to?

So the first mode is called survey-in mode, which is used to determine an estimate of your location, probably by taking the mean of the coordinates you got.

Next, we got RTCM, which is a protocol used to communicate GNSS correction data. But here's a question, does the base station pick up something more than a regular GPS module? I mean, why not just use the NMEA output and re-package it as RTCM yourself? Short answer is that no, because the NEO-6M simply doesn't expose it. However, there's more to it. Essentially, if we get access to the raw data, we could perhaps implement the RTK stuff ourselves. It seems like the RTK functionality that some modules give you are like a software kinda problem.

Anyway, essentially, in QGNSS, there perhaps is a survey-in mode to try and estimate your exact position, and then we can record it or something? And then there's a way to view the RTCM stuff?

So basically, when you view the output using just a serial terminal, we already see RTCM and NMEA. We can then parse it to get your location fix, and RTCM corrections.

Now to communicate those connections, we can do it through different mechanisms, although a common one is to use the internet by using NTRIP. Basically, our computer connected to the base station is responsible for hosting this NTRIP server, and then relay those RTCM corrections through NTRIP correctly?

# Viewing NTRIP corrections

The `str2str` unitility from `rtklib` can act as an NTRIP client.

```
str2str   -in "ntrip://youremail@gmail.com:none@rtk2go.com:2101/LivingOnCrypto"   -out "file://livingoncrypto.rtcm3"   -p <long> <lat> <altitude>   -n 1000
```

Notice that NTRIP just transmits RTCM through the internet. What you get back is still RTCM. 

# Plan

- [x] first use UBLOX software to configure the neo-6m and see what we can do in the GUI software
- [] use QGNSS to see what you can do with the base station
- [] figure out the whole GNSS RTK chain, like, how the GNSS RTK rover talks to the GNSS RTK base station, etc
- [] use QGNSS to try and connect to the base station with the rover
- [] try to see how you would use the stack manually using raw commands (just get a feel, no need to do it actually)
- [] see what kind of library can be used on the two
- [] figure out how to integrate the whole system on traditional quadcopter stack
