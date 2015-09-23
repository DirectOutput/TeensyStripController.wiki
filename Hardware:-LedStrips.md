The TeensyStripController can control ledstrips which are using WS2811, WS2812 and compatible chips (please let me know if you have successfully tested other chips).

Where to buy
------------
Ledsstrips using these chips are widely available, e.g. Ebay, AliExpress, Adafruit (Neopixels). Prices are constanly changing (mostly going down) so check out severeal sources to get a good price.

When buying ledstrips make sure you always order a bit more than the required amount. The strips and leds are low cost china products and it is always good to have some spares at hand if a led fails (if a led fails all leds after the failed led will not work anymore too). Usually you can just cut out the part of the strip with the failed led and solder in a replacement part.

Installing Ledstrips
--------------------
__Injecting power__

WS2811/WS2812 based led strips are a bit picky when it comes to power supply.
First of all, your power supply has to be strong enough. The strips operate on 5 volts and will
consume up to 60mA per RGB-led. That doesn't sound like much, but it adds up fast. E.g. 1
meter of strip with 60 leds will need up to 3.6A. 
If you use a lot of leds, make sure you inject power within you strip as well. I recommend you
inject power at least after every 150-200 leds. Good spots to inject power are both ends of
your leds and if you connect several segments of led strip also on the joints between the led
strips.

__Heat__

Leds strips can get quite warm if bright colors (e.g. white) are shown for a while or if power is not injected at reggular intervals. If you have a chance, it is a good idea to mount the strips on some material which can help the cooling of the strips a bit. Aluminum works great, but be careful about shortcuts (see next paragraph).

__Applying the led strips on conductive material__

Be careful when applying the led strips on conductive material. "Officially" they are isolated on their bottom side, however from experience I can tell that this isolation is not always working.

Therefore I recommend you push only gently when applying the strips on conductive material. Even better is to have some additional non conductive layer beneath the led strip (Scotch tape worked well for me).

If a part of your led strip doesn't work after it has been mounted on conductive material, it
often helps if you gently lift of the strip a bit in the area where the strip stops working.