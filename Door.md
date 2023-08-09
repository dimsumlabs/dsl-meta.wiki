Web interface: [https://door.dimsumlabs.com][3]

Via the interface, it is possible to pair an RFID card for opening the
door. Note that the reader has issues reading Octopus cards reliably.
Pairing a bank card appears to be more reliable.

SSH access:

    ssh -J $YOUR_USERNAME@space.dimsumlabs.com pi@door.in.dimsumlabs.com

Documentation:

  * Adam Höse’s article *Hackman (DSL Door)* on page 210 in [The Field Guide to Hacking][1].

  * Git repo [hackman][2]

  * Git repo [frontdoor-case][5]

  * [Installation on Raspberry Pi][4]

Photos:

  * Outside:
  
    ![Photo of door mechanism from outside](images/door-from-outside.jpg)
    
  * Inside:
  
    ![Photo of door mechanism from inside](images/door-from-inside.jpg)

  * Door plates:

    ![Drawing of door plates](images/door-plates.jpg)
    
  * Connections:

    ![Drawing of connections](images/door-connections.jpg)

[1]: https://www.tfgth.com/
[2]: https://github.com/dimsumlabs/hackman
[3]: https://door.dimsumlabs.com
[4]: https://github.com/dimsumlabs/hackman#installation-on-raspberry-pi
[5]: https://github.com/dimsumlabs/frontdoor-case
