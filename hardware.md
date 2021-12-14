This section is divided in two subsections

* hardware attached to the board
* other hardware

## hardware attached to the board:
In this subsection is described how to attach the leds, reed switches and diodes to the board. Note that the switches and leds must have independent circuits. 

### where to place the leds, reed switches and diodes

![Board detail](Images/board_detail.png)

### wiring diagram (led and reed diode cathodes should be independent)
![Board detail](Images/Esquema_V2.jpg)

### from and back views of the board showing the electronics
![Board detail](Images/board_front.jpg)
![Board detail](Images/board_back.jpg)

### wrap wiring technique
To connect the leds, switches and diodes I first tried to sold them but I was not satisfied with the results so I decided to 
try wire wrapping (see https://www.jameco.com/Jameco/workshop/TechTip/wirewrap.html or https://www.youtube.com/watch?v=yQc22mxoUNI).
So far I am quite happy with the results. I cut many 9 cm wires, peel 2.5 cm in each side and start joining component with these wires. 

You may buy a wrapping tool as [this](https://www.amazon.es/MASUNN-Envoltura-Desenvolver-Herramienta-Prototipos/dp/B07524GKFX/ref=sr_1_7?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=2KX5PB2TRBGNU&dchild=1&keywords=wire+wrapping&qid=1617379577&sprefix=wire+%2Caps%2C188&sr=8-7) or print your own (see https://www.thingiverse.com/thing:4814460/files -> MYWire_Wrap_Tool_auto.stl)

## Other hardware:

The matrix of leds and the matrix of switches are controlled with a HT16K33 and MCP23017 ICs respectivelly. In purity the MCP23017 is not needed since the Raspberry can control directly the switches but I like the idea of making  the board as independent of the raspberry as possible. The wiring diagram is:

### MCP23017 pinout
 ![MCP23017](Images/MCP23017.jpg)
### HT16K33 pinout
 ![MCP23017](Images/ledmatrix.jpg)
### wiring
 ![Wiring](Images/controler.png)
### pcb view
 ![Wiring](Images/pcb_v2.jpg)


