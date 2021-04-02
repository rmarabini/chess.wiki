The Raspberry PI drives the other bits using an I2C bus, so there are only 4 wires to connect to the PI. In this design the reed switch grid is a 8 x 8 matrix which can be controlled by one MCP23017 and the LED driver controls the 8×8 LEDs.

I am assuming that you know how to set up a Pi with the Raspian operating system. As part of the Raspberry Pi configuration make sure you enable I2C in ```rasp-config```.

Test you have I2c configured by typing:

```sudo i2cdetect -y 1```

and you should see:

```pi@raspberrypi:~/$ i2cdetect -y 1
0 1 2 3 4 5 6 7 8 9 a b c d e f
00: — — — — — — — — — — — — —
10: — — — — — — — — — — — — — — — —
20: — — — — — — — — — — — — — — — —
30: — — — — — — — — — — — — — — — —
40: — — — — — — — — — — — — — — — —
50: — — — — — — — — — — — — — — — —
60: — — — — — — — — — — — — — — — —
70: — — — — — — — —
```

Which shows its working, but nothing is connected.

```
Once you are sure the connections are right, boot up the PI, 
and retype:

```i2cdetect -y 1```

You should get:
```pi@raspberrypi:~/$
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- 21 -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: 70 -- -- -- -- -- -- --
```
This shows that you have two devices connected to the Raspberry PI I2C bus with address 21 (MCP23017) and 70 (HT16K3).

Download the code in this repository and test you chess board.

### Tests
The code is written in python3 the command ```pip3 freeze``` returns the following [modules](here). The tester file allows you to execute the following tests, run it with the command ```python3 ./tester.py test_name```:

* led1: switches each led on and off one by one
* led2: switches on the led one by one and does not switch them off 
* led3: switches all leds on
* reed1: shows squares with a piece on
* reed2: detects modification of the board (piece moved)
* both1: led on wherever there is a piece, leds are dinamically updated
* both2: if there is a movement, you get the origin and target square
* chessw: plays chess as white 
* chessb: plays chess as black