# Detailed Description of Design

The model was designed using Autodesk Fusion 360 to be accessible for everyone to download and work with as Fusion 360 is available for free for hobbyists to use. It is also widely supported online and plenty of guides are available to allow for the model parts to be manufactured using almost any method.

## The idea behind the design

The inspiration for this design comes from the way helicopter blade pitch mechanisms are designed. Helicopters are controlled almost entirely by changing the orientation of the main rotor. To go forward and backward, the whole assembly is tilted to direct the generated thrust as required. This can also be done to fly sideways, although turns are coordinated by using both the main and the rear rotors. The amount of overall lift is adjusted using the collective, which changes the pitch of the blades while keeping the throttle application unchanged. This has the effect of pushing a larger volume of air through the rotor 'disk'.

To use this idea on a wind turbine, we need to simply change our frame of reference.

## Rotor

![Rotor Drawing](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/images/Rotor_Diagram.png)

The most crucial reguirement for the rotor is that it must be able to adjust the pitch while still for the rotation of the blades. In helicopters, this is solved by using a swash plate, which is essentially a bearings, poth parts of which are independent from the main rotor shaft. One part rotates at the same speed as the shaft, but crucially, can slide along it to adjust pitch. The other part does not rotate with respect to the main helicopted body and is connected to the servos that actuate the pitch mechanism. This is a requirement as there would be no sensible way to have the servos rotate with the blades.

![Mechaninsm Explained](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/images/Mechanism_explain.png)
![Turbine Blade](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/images/Blade.png)
![Full_Assembly](https://github.com/GuitarCraftMiner/RealTime5-Team-2/blob/master/images/Assembly.png)