# Baseline
Based on the [manuals](IN‐14-Manuals) there is a range of possible operation points.  
To safe some lifetime, choose a operation point near the lower end of the possible range.

The higher the power on the tube, the shorter its lifespan and the geater the cathode poisoning effect (*but the shinyer it glows...*).

## Operation point
* Supply = strike voltage ($U_S$): **170V**
* Maintain voltage ($U_N$): **140V**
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
![Driver](https://github.com/user-attachments/assets/c69c8425-b137-4859-a985-ce87ff567a48)

## Anode resistor
Collector-Emitter voltage $U_{CE}$ of the `MPSA42` will be neglected.

### Digits resistor
This one is the common one at the anode.  
$R_{A} = \frac{U_S - U_N}{I_d} = \frac{170V - 140V}{2,5mA} = 12k\Omega$

### Comma resistor
This is the additional one on the comma cathode.  
$R_{C} = \frac{U_S - U_N}{I_c} - R_{A} = \frac{170V - 140V}{0,4mA} - 12k\Omega = 63k\Omega$

## Base resistor
On the base connection of the `MPSA42` transistor will be $U_{PI} = 3,3V$ of the RPI Pico GPIO.  
The current gain is current-dependent after some testing might be at defined operation point approximately $h = 35$.  
Base-Emitter voltage $U_{BE}$ is about 0,7V.

### Digits
$R_{Bd} = \frac{U_{PI}-U_{BE}}{\frac{I_d}{h}} = \frac{3,3V-0,7V}{\frac{2,5mA}{35}} = 36,4k\Omega$

### Comma
$R_{Bc} = \frac{U_{PI}-U_{BE}}{\frac{I_c}{h}} = \frac{3,3V-0,7V}{\frac{0,4mA}{35}} = 227,5k\Omega$