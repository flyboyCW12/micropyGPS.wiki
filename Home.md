# Welcome to the flyboyCW12 micropyGPS wiki!

_First a big thanks to all those who contributed to the micropyGPS effort this far.  "I fly on the wings of eagles" as they say._

This is a humble project (an apaptation of the micropyGPS concept) aimed at addressing my own requirements for a stand-alone GPS Beacon to meet legal requirements when flying model aeroplanes (drones - ugh!) in France.

I hope this wiki will help to keeps the project thinking clear and in addition facilitate the tracking of where the inspiration and information used has come from.

To that end here is a list of important links to information sources with a brief description of each:

## Micropython Links

1. [MicroPython Website](https://micropython.org/)
The main Micropython website.  Go here to look for information about Micropython if you can't find answers here (i.e. often the case)
2. [Python - Helpful Docs (?) on Working with Unicode](https://docs.python.org/3.10/howto/unicode.html)  !Heavy going - Keep for Reference just in case!
3. [The Python Tutorial from Python Docs](https://docs.python.org/3.10/tutorial/)  A definitive reference work on Python coding

## Development Boards (ESP32 and ESP8266 its predecessor)

1. [Quick Guide to the ESP8266 board](https://docs.micropython.org/en/latest/esp8266/quickref.html)  This board pre-dated the ESP32 board which is what is being used for this project.  That said a lot of the content is still relevant to the ESP32 board and is covered more deeply in this document.  Worth checking out
2. [Quick Guide to the ESP32 Board](https://docs.micropython.org/en/latest/esp32/quickref.html)  The main micropython reference document to get you started with writing code for the ESP32 board
3. [Random Nerd Tutorials on ESP32 Pin Outs](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/)  A very good reference site.

## MicropyGPS Related Links

1. [Important early forum thread re development of the micropyGPS code](https://forum.micropython.org/viewtopic.php?t=452)  To date (June 2022) I have not fully reiewed the content of this thread but on the face of it, it seems very important!
2. [micropyGPS on Github](https://github.com/inmcm/micropyGPS)  Where it all started for this project.  Look here first for answers to all things micropyGPS
3. [Tech to Tinker Blogspot on their micropyGPS/ESP32 Project](https://techtotinker.blogspot.com/2021/09/047-micropython-technotes-e108-gps.html)  A useful project reference as it features both the ESP32, Micropython and the micropyGPS code.

## NMEA-0183 Related

1. [NMEA-0183 Wiki Page](https://en.wikipedia.org/wiki/NMEA_0183)  An introduction to the 0183 standard.  More information is needed I suspect!
2. [James Madison University Computer Science Pages](https://w3.cs.jmu.edu/bernstdh/web/common/help/nmea-sentences.php)  Quite a good summary (I think) of the important sentences being transmitted by GPS sensors. 

## GPS Hardware/Software

1.  Beitian BN-180 GPS Sensor.  The manufacturers have been asked where one can download a copy of the installation manual (software set up etc.)  One source indicated that there was no flash on this device so storing set up data would not be possible.  However the defaults are understood to be 9600 baud and NMEA protocol.  It must be possible to change that surely - question is how?  This can be done using u-center.