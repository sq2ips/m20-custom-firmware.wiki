# What are radiosondes?

Radiosondes are devices used for atmospheric sounding while being carried by helium or hydrogen balloons. They are used extensively by meteorological institutes in many countries.

Sondes are equipped with temperature, pressure, and humidity sensors, a GPS receiver, and a radio module for sending collected data.
There are many radiosonde models; the most popular one is the [Vaisala RS41](https://www.vaisala.com/en/products/weather-environmental-sensors/upper-air-radiosondes-rs41-rs41-e-models). It is used worldwide by many countries and is well understood. There is an excellent firmware project for it called [RS41ng](https://github.com/mikaelnousiainen/RS41ng).

There are also other brands of radiosondes. The one this project focuses on is the [Meteomodem M20](https://www.meteomodem.com/m20), which is used in Poland by the national weather institute ([IMGW](https://imgw.pl/)).

# How can I get a radiosonde?

Sondes are launched very often by meteorological institutes. They transmit their position over radio using an unencrypted protocol, so it can be received by anyone. After the sounding ends, the balloon bursts and the sonde falls to the ground. Anyone is then allowed to collect it because it no longer serves any purpose for the meteorological institute. On an attached label, it is stated that the device should be thrown into the trash (please don’t :) ).

There is a great project for receiving all kinds of sondes using an SDR receiver called [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx). You can install it yourself to track sondes in your area. There are many receivers already sending data to [Sondehub](https://sondehub.org/) and [radiosondy.info](https://radiosondy.info/), so you can track balloons using the collected data there.

# What can I do with the M20 radiosonde?

Radiosondes are great development boards, and the M20 is no exception. With an STM32 microcontroller, several sensors, a GPS receiver, and a radio module, it can be used for a variety of purposes and projects.

The goal of this project is to write custom firmware for use in high-altitude balloon flights, allowing a recovered sonde to be reprogrammed and reused.

# What are high-altitude balloon flights?

High-Altitude Balloon (HAB) flights are amateur initiatives aimed at launching radiosondes into higher parts of the atmosphere, tracking their positions, and optionally collecting data from various sensors such as temperature, pressure, or radiation.

There is a project that brings together many HAB activities called [Project Horus](https://github.com/projecthorus). It provides a high efficiency protocol [Horus Binary](https://github.com/projecthorus/horusdemodlib/wiki) designed for balloon flights with a decoder and map [Amateur Sondehub](https://amateur.sondehub.org/).