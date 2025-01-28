# MOTOR SIZING CALCULATIONS
## Conveyor Belt
| Dimension      | Side 1               | Side 2            |   curve   |
|----------------|----------------------|-------------------|-----------|
| **Length (l)** |  0.1m                | 0.1     m         |    17.5   |
| **Breadth (b)**|  0.32 m              | 0.32    m         |    1.25   |
| **Height (h)** |  0.04 m              | 0.04    m         |    N/A    |
| **Volume (V)** |  0.00128 m³          | 0.00128 m³        |    21.875 |

<br/><br/>

Total Volume = 21.87m³

<br/>

mass for acrylic sheet=D*V
    = 1.18*0.00256 KG <br/>
    = 0.0030208Kg
mass for Nylon rod=D*V
    = 1.15*21.875 KG <br/>
    = 25.15 Kg
<br/>

Force (F) = ų × mg
         =0.6 * 25.15 *9.8*10^-6 <br/>
=147.6762/m²

<br/>

Torque=R*F*(FOS)<br/>
=1.6*1.51*1.47*10^-4<br/>
=3.5 -> 3.6  kg/m <br/>
So for 3.6 kg/m we need 60RPM Motor

<br/>

## Crank Slider
| Dimension      |    Y-TOP    |     Y-base   |     Circle_1     |    Circle_2     |     Crank     |
|----------------|------------ |--------------|------------------|-----------------|---------------|
|**Length (l)**  |   7.5       |     4.4      |       2.9        |       2.9       |     0.06      |
|**Breadth(b)**  |   1.3       |     2.3      |        5         |       5         |       5       |                  
|**Thickness(t)**|   10        |     10       |       N/A        |       N/A       |      N/A      |
|**Volume**      |   97.5      |   101.2      |       14.5       |       14.5      |      0.3      |
------
Total Volume = 228 m³
<br/>
mass=D*V
    =1.18*228<br/>
=269.04 KG

<br/>

Force (F) = ų × mg<br/>
      =0.6*269.04*9.6*10^-3<br/>
      =1.54967 N/m²<br/>
<br/>
Torque=R*F*(FOS)<br/>
=3.7*1.54*1.5<br/>
=3.5 -> 3.6 kg/m <br/>
So for 3.6 kg/m we need 60RPM Motor<br/><br/>

***
## Rack & Pinion
| Dimension      |       Base        |       Rack      |        Pinion      |   
|----------------|------------------ |-----------------|--------------------|
|**Length (l)**  |      0.15         |      0.15       |         N/A        |
|**Breadth(b)**  |      0.16         |      0.01       |         0.2        |
|**Height(h)**   |      0.00002      |      0.01       |         N/A        |
|**Volume**      |      0.00000048   |     0.000015    |        0.6284      |

Total Volume =0.6284m³

<br/>
mass=D*V
    =1.18*0.6284<br/>
=0.741KG

<br/>

Force (F) = ų × mg<br/>
      =0.6*0.741*9.6*10^-3<br/>
      =4.26N/m²<br/>
<br/>
Torque=R*F*(FOS)<br/>
=0.9*4.26*1.5<br/>
=5.46 -> 5.7kg/m <br/>
So for 5.7 kg/m we need 30RPM Motor<br/><br/>

***
# ADAPTER CALCULATIONS

Power adapter

Power supply for electronic devices.


- DC:-

  Operating Voltage = 12V

  Load current = 300mA

  4 x 300mA = 1200mA @ 12V

  We multiply it by 1.2 
  
i.e factor of Safety

  1200 x 1.2 = 1440 mA @ 12V
