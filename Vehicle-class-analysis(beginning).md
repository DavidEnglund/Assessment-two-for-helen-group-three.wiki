# the vehicle class:
### this object store all the details of a vehicle for the hire car company.

 
this class takes three parameters (manufacturer, model and year) and
has a private journey and fuel purchase objects as well.
It has 3 methods - the main(constructor)method,
the print details method and the add km method.
 

the main constructor method of the object can either take no arguments and sets some defaults
or take three arguments of manufacturer, model and year.
it sets the defaults to:
manufacturer= "central"
model="ITWEB"
makeYear="2014"
it also initialises the two private object of journey and fuelPurchase.
and the fuelperchase object gets a default argument of 125.6 
the fuel purchase argument isn't taken as a main method argument



the print details method print out the car details line by line.
An example of the current output is:
Manufacturer: toyota
Model: yaris
Make Year: 2006
Total Kilometres Travelled: 25000
Total Services: 3

the add kilometres method simply runs the journey objects add kilometres method.

Flowchart:
![Vehicle Class flowchart](https://cloud.githubusercontent.com/assets/11342550/6745349/e8c87fce-cef0-11e4-8d5e-0720a43d8a82.png)