Hi.

I have a project in mind, which can be said to be more of a hobby than a professional one.

I need to measure the RMS voltage of the power grid, which must be 127VAC, however, that value varies on some occasions, so it is necessary to constantly visualize it.

A practical and effective solution would be to buy a voltmeter (digital or analogue) and that would be the whole challenge.

![Conventional digital voltmeter](https://m.media-amazon.com/images/I/71lKk9gu6rL._AC_UF1000,1000_QL80_.jpg)

However, since this is something I want to do for fun, I decided to build the voltmeter with elements I have, such as some microcontroller samples I acquired back in the day, but have never put them to practical use.

The first idea that occurred to me was to use a chip that is already a digital voltmeter. 

![Digital voltmeter on a chip](https://www.eleccircuit.com/wp-content/uploads/2013/01/digital-voltmeter-circuit-diagram-using-ICL7107.png)

This solution, I also think, would not be a big challenge. Obviously the PCB design and the placement of the elements would be something fun, but I prefer to write some code as well.

So I have decided to give it an additional plus. Apart from simply measuring and displaying the RMS voltage, I am going to add two more functionalities:

1. Using a push button, the hardware will stop displaying the voltage, and instead indicate the network frequency.

2. If the voltage is lower than a minimum value or higher than a maximum value, an acoustic signal will be activated to report said problem in the network.

Below I show a rather rough and incomplete block diagram of the hardware: