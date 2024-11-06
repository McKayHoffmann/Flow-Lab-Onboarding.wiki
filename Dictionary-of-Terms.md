# Airfoil Analysis
## Definitions

**- Coefficient of Drag (2D), _c<sub>d</sub>_**
> Used to calculate the frictional drag force on an object

![image](https://github.com/user-attachments/assets/474c0e05-1d08-47f6-ad40-91d113af1b71)

**- Skin friction coefficient, _C<sub>f</sub>**
> The friction caused by viscous airflow passing directly over the wing.

![image](https://github.com/user-attachments/assets/44f1bd06-3f0c-4b66-83a4-72a06b7d0ca1)
![image](https://github.com/user-attachments/assets/e13f1552-1250-4905-8bb9-b06287a4137b)


**- Pressue drag**
> The drag caused by a pressure difference in the front of a body and the back of a body. A body moving through high velocity air will cause high pressure at the face of first contact, and a wake will be left behind the body that has low velocity, low pressure air. Air naturally wants to go from high pressure to low, therefore there will be a drag (because this force is moving against us).

**- Wake**
> An area of low pressure air (which often can circulate) that lags behind a body moving through a fluid due to flow seperation. 

**- Flow seperation**
> As air moves over the top of the wing, it gains velocity. According to fluid mechanics and Bernoulli's principle, higher velocity means lower pressure. Therefore, there will be a lower pressure across the upper surface of a wing (which makes sense because the different pressures on the bottom and the top of the wing is what creates lift.

> As this low pressure, high velocity air traverses across the wing it eventually needs to recombine into the freestream velocity air behind the wing. This air is moving slower and has a higher pressure. This means that the air travelling over the top of a wing needs to transition from a high velocity, low pressure environment to a low velocity, high pressure environment. This is called the *pressure gradient* Air always wants to go from high pressure to low pressure, so energy is required to make this transition.

> Due to skin friction experienced as the air passed over the top of the wing, velocity and energy was lost. The air does not have enough energy to smoothly make the transition from low pressure to high pressure, so it instead seperates from the wing surface. This is called *flow seperation*. This creates the wake and causes by far more drag (pressure drag) than skin friction and is the worse-case scenario. 
>> Methods have been developed to delay flow seperation. Turbulent air has more energy than laminar air, so some methods purposely create turbulent flow at some point in the wing to give the air more energy and delays flow seperation. This is what vortex generators do on airplanes.

![image](https://github.com/user-attachments/assets/729a3aa7-515f-498f-9b41-ae93f41854b7)

**- Induced drag/Lift-induced drag/Vortex Drag/Drag due to lift**
> The drag caused by lift. According to Newton's 3rd law, as the airplane is forced upwards by the air, the air is forced downwards (which required energy). Therefore some of the energy we spent for lift went into the air and not into our aircraft, and the energy was "wasted". This is unavoidable, which is why it is called induced drag.


**- Coefficient of Lift (2D), _c<sub>l</sub>_**
> Used to calculate the lift force of an object.

![image](https://github.com/user-attachments/assets/d855a872-d171-46a7-b253-2e8a361cdd91)

**- Coefficient of Moment (2D), _c<sub>m</sub>_**
> Used to calculate the pitching moment of an airfoil.

![image](https://github.com/user-attachments/assets/8fbd3396-7bda-4e95-8602-96c9599aa440)


**- Coefficient of Pressure, _C<sub>p</sub>_**
> A way to normalize the difference in pressure over a solid body by normalizing it with dynamic pressure.

![image](https://github.com/user-attachments/assets/47ff9208-b0cb-46a5-b568-7a225d571be8)


**- Parasitic Drag**
> The combination of both skin friction drag and pressure drag.

**- Circulation**
> Circulation is a concept that, roughly speaking, measures the rotation of the flow.

**- Angle of Attack, _&alpha;_**
> Angle between the relative wind and the chord line.
>> An increase in the angle of attack results in an increase in the lift, but can lead to a stall if the stall angle is met/exceeded.

![image](https://github.com/user-attachments/assets/f30885cb-c8bf-45f3-bdb2-b6b985c5b145)


**- Airfoil Polar**
> An airfoil polar is a file or diagram that defines the aerodynamic coefficients of an airfoil, or a plot that compares an airfoil's drag and lift.

![image](https://github.com/user-attachments/assets/42200782-3198-489d-83aa-5782207b67f8)


**- Lift Curve Slope**
> A region where the coefficient of lift increases linearly as the angle of attack increases.

![image](https://github.com/user-attachments/assets/5edde97c-7701-4380-982b-14900df598a8)


**- Stall**
> Lift suddenly decreases and drag increases due to increasing the angle of attack.

**- Stall Angle**
> Angle of Attack at which stall occurs.


![image](https://github.com/user-attachments/assets/292d8696-5610-494a-8be5-774ad483a46f)

**- Chord Line**
> A straight line joining the leading and the trailing edge.

**- Chord, _c_**
> The distance between the leading edge and the trailing edge of an airfoil.

**- Mean Camber Line**
> A line joining the leading and trailing edge that is equidistant from the top and bottom surfaces.
>> If the camber line is above the chord line, lift is generated upwards. If the camber line is below the chord line, lift is generated downwards.

**- Camber**
> Distance from the camber line to the mean chord line.

**- Airfoil Thickness**
> The distance from the top surface to the bottom surface of an airfoil.

**- Freestream Velocity, _V<sub>&infin;</sub>_**
> The velocity of a fluid in an undisturbed flow, far away from any boundries or obstacles. In the case of an airfoil, it is the velocity of the fluid before interacting with the airfoil.

**- Dynamic Pressure, _q_**
> ![image](https://github.com/user-attachments/assets/99650668-b3b1-4635-bf56-b936c46c55e1)


**- Reynolds Number, _Re_**
> A dimensionless number that helps us predict the behavior of fluids. In short, it is the inertial forces / viscous forces. If the inertial forces dominate, we will have a high Reynolds Number and turbulent flow. If the viscous forces dominate, we will have a low Reynolds number and laminar flow. To summarize, high Reynolds Number = Turbulent flow, low Reynolds Number = Laminar Flow. 

![image](https://github.com/user-attachments/assets/5b8a2b90-3994-4d0f-89d7-a8a7fe0eb775)


**- Mach Number, _M_**
> The speed of an aircraft or airflow in terms of the speed of sound. 

![image](https://github.com/user-attachments/assets/0f340ddf-f641-46d5-b1f1-7e057888d6e9)


**- Critical Mach Number**
> The mach number of the airplane at which the speed of airflow over the wind meets Mach 1 (the speed of sound) but does not exceed it. In other words, the speed of an aircraft at which the airflow over the wings is moving at the speed of sound.

**- Pitching Moment**
> Torque or twisting force on an airfoil caused by the aerodynamic forces acting on it.

**- Center of Pressure**
> Resultant lift vector (pitching moment is 0)

![image](https://github.com/user-attachments/assets/65dbc9c8-2582-43d0-9ca1-54cd28b3af26)


# Vortex Lattice Method
## Definitions

**- Wing Span, _b_ **
> A planar projection of the lateral extent of the wing.

**- Sweep, &Alpha; **
> An angle that is usually measured at the quarter-chord line, though sometimes at the leading edge. In simple terms, the angle that the wing is swept back 
![sweep-angle-definition-complete-e1584879387238](https://github.com/user-attachments/assets/57028bb7-b3b3-4e6e-92e0-08c027091bae)
from being orthagonal.

**- Dihedral, &phi; **
> An angle at which the wing is pulled upwards.
![Anhedral-v-dihedral-share-preview](https://github.com/user-attachments/assets/d325611c-44d6-4fd7-8a9d-9dac6eaa88d1)

**- Twist, &theta; **
> Wing twist is an aerodynamic feature to adjuct lift distribution along the wing. Twist is usually measured about the quarter chord. Twist is often defined as piecewise linear. Twist can vary along different parts of the wing.
![download](https://github.com/user-attachments/assets/b76c5808-57ba-473e-bba0-239574aa8442)

**- Apect Ratio **
> AR = b<super>2</super> / S<sub>ref</sub>
![image](https://github.com/user-attachments/assets/22deb771-f4f7-4307-8264-9769249c6d94)

**- Taper ratio**
> How the tip chord compares to the root chord.

**- Mean aerodynamic chord**
> A chord-weighted average chord. This can be idealized as the length of the chord of a rectangular wing that has the same area and the same aerodynamic characteristics of the original wing. Wherever the real wing has the same chord as the mean aerodynamic chord is where this hypothetical rectangular wing lies.
![image](https://github.com/user-attachments/assets/8a0ee5da-0bc7-4284-8946-933f47224142)


