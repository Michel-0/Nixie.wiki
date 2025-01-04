# Baseline
Based on the [manuals](IN‐14-Manuals) there is a range of possible operation points.  
To safe some lifetime, choose a operation point near the lower end of the possible range.

The higher the power on the tube, the shorter its lifespan and the geater the cathode poisoning effect (*but the shinyer it glows...*).

## Operation point
* Supply = strike voltage ($U_s$): **170V**
* Maintain voltage ($U_m$): **140V**
* Current digits ($I_d$): **2,5mA**
* Current comma ($I_c$): **0,4mA**

This is also pretty much identical to other nixie driver dimensioning found on the internet.

*Info note*:  
Each digit has a different cathode surface size, so actually each digit *should* have its individual and distinct resitstor value.  
For simplicity we'll ignore that and accept, that the power load and current on each digit will slightly differ.  
Because of the operational range window in the manual this shouldn't be a problem.

# Resistor dimensioning
## Concept
Basic layout for understanding.
![Driver](https://github.com/user-attachments/assets/a6680a92-fffa-439e-ab16-8373fa1b85fc)

## Anode resistor
Collector-Emitter voltage of the `MPSA42` will be neglected.

### Common resistor
First the common anode resistor for digits and comma.  
Designed for digits, since it's the smaller one:

$R_{A} = \frac{U_s - U_m}{I_d} = \frac{170V - 140V}{2,5mA} = 12k\Omega$

### Comma resistor
The commas need an additional resistor on row on their cathode, since the common anode one only is to small.

$R_{C} = \frac{U_s - U_m}{I_c} - R_{ad} = \frac{170V - 140V}{0,4mA} - 12k\Omega = 75k\Omega - 12k\Omega = 63k\Omega$

## Base resistor
On the base connection of the `MPSA42` transistor will be $U_O = 3,3V$ of the RPI Pico GPIO.  
The current gain is current-dependent and will be at defined operation point approximately $h = 25$.  
Base-Emitter voltage $U_{BE}$ will be neglected here.

### Digits
$R_{Bd} = \frac{U_O}{\frac{I_d}{h}} = \frac{3,3V}{\frac{2,5mA}{25}} = 33k\Omega$

### Comma
$R_{Bc} = \frac{U_O}{\frac{I_c}{h}} = \frac{3,3V}{\frac{0,4mA}{25}} = 206,25k\Omega$

## Transition to PCB
One last simplification among all others already mentioned:  
To make it easier (*and cheaper*) to order all necessary parts there should be as much identical resistors as possible.
* $12k\Omega$: common anode resistor.  
**1** per tube.
* $33k\Omega$: digits base resistor and 2 of them as cathode comma resistors.  
**12** per tube.
* $100k\Omega$: 2 of them as comma base resistors.  
**2** per tube.

These will also be usable for the IN-3 colon dot tubes.