Welcome to the donationbox wiki!

Please also check the online Version on: [t3tg.de](http://www.t3tg.de)

This project has been inspired by this advice box: [Penny-for-your-thoughts](http://blog.notdot.net/2012/09/Penny-for-your-thoughts)

The code is written in python and can be downloaded here:
https://github.com/arachnid/advisor/

My first goal was to build something similiar to Nick's box. The difference is: my box has less features. No buttons and no lcd display. Just insert coins and wait for the print. 

My next step was adding a new feature: the camera. While you wait for your printout the webcam is taking a picture which is printed together with the text.

Next step ... maybe upload the picture somewhere to make it public?!

![Donationbox](http://svi.t3tg.de/fileadmin/git/image.jpeg)

![Wiring](http://svi.t3tg.de/fileadmin/git/image_1.jpeg)

![Printout](http://svi.t3tg.de/fileadmin/git/image_2.jpeg)

raspberrypi as webserver

Howto setup noip:
http://raspberrypihelp.net/tutorials/29-raspberry-pi-no-ip-tutorial

Howto give your raspberry a static IP:
https://www.modmypi.com/blog/tutorial-how-to-give-your-raspberry-pi-a-static-ip-address

Howto install flask instead of apache:
http://flask.pocoo.org/

The final Webserver:
http://svipi.noip.me:5000/

Finally the Webserver is online and all donations and Fortune messages can be seen not only in the printout but also on the Website.