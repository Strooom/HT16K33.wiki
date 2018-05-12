May 12 2018 - Arduino Day!

A few weeks ago I was requested to build a prototype for a timing device with 6 timers and counters, each with their own display. It was not the famous 'back-to-the-future' clock, but it was something close...

![Back to the Future Clock](https://github.com/Strooom/HT16K33/blob/master/extras/images/back-to-the-future.jpg)

My customer ordered the parts from [Adafruit](https://www.adafruit.com/product/879).

![4-digit 7-segment Display by Adafruit](https://github.com/Strooom/HT16K33/blob/master/extras/images/4-digit%207-segment%20HT16K33-driver.jpg)

It turned out to be an elegant solution, as with these devices you can easily hook up to 8 displays on a single I2C bus.

As usual, the driver-software from Adafruit was ok to get started, but in order to deliver a more robust solution, I decided to write my own driver.
