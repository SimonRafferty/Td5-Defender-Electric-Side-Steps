# Td5-Defender-Electric-Side-Steps
Will fit any model which does NOT have an underseat tank - Td5, Tdci and I suspect any 110 / 127 / 130.  It may also clash with side bars / rock sliders if they extend down or inward towards the chassis than a standard sill.  A standard sill is 73mm tall and 14mm deep.

Here's a video of the operation: https://www.youtube.com/watch?v=YscIpvaFIHY

They are made from Laser-Cut 304 Stainless Steel and use IGUS Flanged Bushes as bearings (available from RS).

The files attached include a STEP file for the assembly as well as all the individual parts.  If you upload the STEP files to a service such as Fractory https://fractory.com/ in the UK, they will give you an immediate price.  It will report a folding error with a couple of the parts.  You can ignore these as it's due to holes being too close to folds.  The holes that cause a problem are the treads on the step - so they are don't need to be perfect slots.

Flat parts are saved as DXF while folded parts as STEP - make sure you get both types cut & folded

I've released this under an MIT Licence, meaning you can do what you like with it, including selling it commercially so long as you credit me (Simon Rafferty) and link to this repo.

The Fastener part numbers are from Orbital Fasteners: https://www.orbitalfasteners.co.uk

**Bill of Materials:**
* 1 Set of Laser Cut & Folded parts
* 1 Pair of 2 Pin Nissan Front Window Motors: https://www.aliexpress.com/item/1005010042490887.html
* 2 Hyundai 6098-0135 Connectors for Window Motors: https://www.aliexpress.com/item/1005005929390466.html
* 16 IGUS WFM-0810-04 Ribopolymer Bushes: https://uk.rs-online.com/web/p/plain-bearings/2724551
* 20 x M8x20 A4 Button Head Screws: 5520460
* 8  x M6x20 A4 Button Head Screws: 5520330
* 10 x M6x16 A4 CSK Screws: 5500370
* 40 x M8 Form C Washers: 3231025
* 20 x M6 Form C Washers: 3231010
* 20 x M8 Nyloc Nuts A4:  2441020
* 10 x M6 Nyloc Nuts A4: 2441010
 
*Either:*

* 2 x M6x100 A4 Button Head Screws: 5520430
  
*Or:*

* 2 x M6x20 A4 Button Head Screws: 5520330
* 2 x M6 Riv-Nuts: 1641095

To attach the step to the chassis you can either use a 100mm bolt straight through a pre-existing chassis hole, or drill out the hole to accept a riv-nut and bolt to that.  Bolting through the chassis is my preferred option but you might need hands like Mr Tickle to reach the inside as it's right on top of the gearbox mounting.  Access through the middle seat box hole is easy though.

The steps do not have any kind of electrical end-stops for the motors - so the motors just keep trying until they burn out.  Obviously that's undesirable so I've designed two control methods:

**Control Method A (Simple)**
Use a 2 way momentary rocker switch such as: https://www.amazon.co.uk/Heschen-Rocker-Switch-Momentary-Terminals/dp/B07GZG37PT
which will fit in the hole under the dash binacle on the right hand side.
To stop the motor from drawing too much current (each can draw 25A at stall), you need to fit a 5A PTC Fuse in series.  These limit the max current to 5A which is plenty to operate the step but not enough to burn out the motor even if you leave it engaged for several seconds.
You will need one of these in line with each motor:  https://oshwlab.com/simonrafferty/side-step-controller

**Control Method B (Interior Light)**
Alternatively, the steps can be controlled by the interior light.  When the light switches on, it starts a 3 second timer and powers both motors through 5A PTC Current Limeters in one direction.  When the light switches off, it powers the motors for 3 seconds in the opposite direction.

I tapped into the wire to one of my door switches which travels up the A pillar and comes out inside either wing.  I connected that to the trigger input.
The circuit is **NOT WATERPROOF** so needs to be placed somewhere protected from moisture.  Inside the dash binacle is an option.
See here for details: https://oshwlab.com/simonrafferty/side-step-controller
The oshwlab listing contains three versions of the controller.  The simple (above) this one, and another with 2 fuses on a single board as a 3rd option.

You are probably thinking the IGUS Polymer bushes are a bit expensive at about £0.50 each, hey, I could 3D print some for almost nothing.  You could, but my experience says these are worth the cost.  They survive long term in wet mud which will destroy any other plastic or metal bushing super quick.  Your choice though!
