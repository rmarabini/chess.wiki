# Raspberry PI Chess Computer



This site describes a fully working chess computer that recognizes piece positions using reed switches and signals its move using a LED on each square. One of the players is a human being and the other a computer. This is not a DIY instructable page but a set of helpful suggestions. The initial idea was to implement a chess board as the one described at http://chess.fortherapy.co.uk/home/ but soon I realize that my skills where better suited for other approach. The board in printed in a 3D printer and the software is written in python. Follows a video of an actual game, human is white while computer is black.

[video showing the project in action](Videos/chess.mp4)

## The parts list is:
* Raspberry Pi (I used 3B)
* 64 5mm leds (https://www.amazon.es/gp/product/B00NQ7783G/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
* 64 Reed switchs (https://www.amazon.es/QitinDasen-Interruptor-Leng%C3%BCetade-Magn%C3%A9ticas-Normalmente/dp/B07ZD4JF76/ref=sr_1_10?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1NFEUKTM08T4T&dchild=1&keywords=reed+switch&qid=1617352659&sprefix=reed+switch%2Caps%2C174&sr=8-10)
* 64 6mm x 3mm Neodymium magnets (https://www.amazon.es/gp/product/B07D33PG7Y/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)
* 64 IN4148 diodes (https://www.amazon.es/gp/product/B07ZCVQ6KJ/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
* MCP23017
* HT16K33 16×8 LED Matrix Driver (https://www.amazon.es/Appearanice-Desarrollo-impulsi%C3%B3n-Control-Ht16k33/dp/B08XXJ55W2/ref=sr_1_4?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&dchild=1&keywords=HT16K33+16%C3%978+LED+Matrix+Driver&qid=1617357218&sr=8-4)
* Lost of cable (https://www.amazon.es/gp/product/B001IRVDV4/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)
* Chess pieces (https://www.amazon.es/gp/product/B0060768GM/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)
* PCB (https://www.amazon.es/gp/product/B074HFCW9V/ref=ppx_yo_dt_b_asin_title_o06_s01?ie=UTF8&psc=1)
* About 1kg of PLA  3D-Filament (white and black)
* Wire wrapping tool (https://www.thingiverse.com/thing:4814460)

## Instructions

I have divided the project in three parts:

* [Board and Pieces](Board-and-Pieces)
* [Hardware](hardware)
* [Software](software)