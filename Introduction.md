# What are radiosondes?
Radiosondes are devices used for atmospheric sounding while being carried by a helium/hydrogen balloons. They are used extensively by meteorological institutes in various countries.

Sondes are equipped with temperature, pressure and humidity sensors, GPS receiver and a radio module for sending collected data.
There are many radiosonde models, the most popular is the [Vaisala RS41](https://www.vaisala.com/en/products/weather-environmental-sensors/upper-air-radiosondes-rs41-rs41-e-models), it is used world wide by many countries and well understood, there is an excellent firmware project for it called [RS41ng](https://github.com/mikaelnousiainen/RS41ng).

There are also other brands of radiosondes, the one that this project is focuses on is the [Meteomodem M20](https://www.meteomodem.com/m20), used here in Poland by the national weather institute ([IMGW](https://imgw.pl/)).

# How can I get a radiosonde?
Sondes are launched very often by meteorological institutes, they are sending position over radio, the protocol is not encrypted, therefore it can be received by anyone. After their sounding ends, the balloon bursts and the sonde falls to the ground, anyone is then allowed to collect it because it no more servers any use to the meteorological institute. On a label attached they write that this device should be thrown into trash (please don't :) ).

There is a great project for receiving all kinds of sondes using a SDR receiver called [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx), you can install it yourself to track sondes in your area. There are many receivers out there already sending data to [Sondehub](https://sondehub.org/) and [radiosondy.info](https://radiosondy.info/) so you can track the balloon from collected data there.

# What can I do with the M20 radiosonde?

Radiosondes are great dev-boards, M20 is no exception having STM32 microcontroller, some sensors, GPS and radio module it could be used for a variety of purposes and projects.
The goal of this project is to write custom firmware for its usage in high altitude balloon flights, such that a found sonde can be reprogrammed and used in one.

# What are high-altitude balloon flights?

