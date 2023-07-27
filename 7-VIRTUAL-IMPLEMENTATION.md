# 7.1 3D MODELING
## 
 
3D model of conveyor part
-
![WhatsApp Image 2023-06-05 at 14 54 56](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/57f5d4a5-4f16-4b04-b50b-b55ecefc0148)


![WhatsApp Image 2023-06-05 at 14 54 57](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/a7223bed-2915-4edf-9d18-48c4290c7516)
 

![WhatsApp Image 2023-06-05 at 14 54 58](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/e7cf54a2-34ce-4ce7-861c-49685f42ec1f)


 3D model of stopper:
 -
![WhatsApp Image 2023-06-05 at 13 38 53](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/4ad42b27-e32b-4bc3-91d4-dabe8f8e7329)



 3D model of integrated parts of box shifting machine:
 -
![WhatsApp Image 2023-06-05 at 13 38 54](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/b71ff4a3-23d9-406f-ba00-ee7a12030e09)




![WhatsApp Image 2023-06-05 at 13 38 54](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/f0945c23-f268-4023-b132-b0ce3d575263)





























# 7.2 CIRCUIT DIAGRAM OF INDIVIDUAL PARTS



![image](https://github.com/H-division-2022-2023-even/Repo15/assets/130581821/10f73329-7f6c-4de6-8204-3d360a3fc33c)

![Fantastic Snicket](https://github.com/H-division-2022-2023-even/Repo15/assets/130581821/bfe540c5-bfd8-49ab-a4bb-68ef74a2e4dc)

![image](https://github.com/H-division-2022-2023-even/Repo15/assets/130581821/c4832006-1de4-4890-91bc-74307c33cc7d)
# CIRUIT DIAGRAM OF FULL SYSTEM
![image](https://github.com/H-division-2022-2023-even/Repo15/assets/130581821/6ffe0994-d911-46e7-977b-004931e618aa)
































# 7.3 BILL OF MATERIALS
BILL OF MATERIALS
--
MATERIAL | DESCRIPTION | QUANTITY
---------|-------------|----------
Acrilic sheet | 6mm (180*950mm) | 2
Foam sheet | 4mm | 2
Nuts and Bolts | L=15mm and D=4mm | 10
Washers | 8mm and 4mm | 10
Wood | 20(800*20mm )| 4
Jeans | 2000mm | 1
LED lights | red,blue,green | 3
Single strand wire |   | 1 packet
Fevicol |   | 1
Fevibond |   | 1
Nylon rod | diameter:5mm  | 2
Jumper wries | male to female | 15
Jumper wries | male to male | 15
L clamps | 2inches | 4
Wooden Bars | 40(200*20mm) | 4
Aluminum square pipe | 12*12mm | 4
Insulated Tape |   | 1



# 7.4 Flow chart
 Flow chart for shifting subsystem
 -
![image](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/fe0b8fee-397d-4dc4-b7b3-0296750dfe5b)



 Flow chart for sorting subsystem
 -
 
![image](https://github.com/H-division-2022-2023-even/Repo15/assets/130587227/c710c073-8464-497f-b8d0-a67e89fa9c49)
 
  










#7.5 Motor sizing  
-
motor sizing for DC motor
-

Volume of below box = l * b * h
                   =(4 * 20 * 30 )
                   = 2400cm^3 = 9600cm^3



Volume of Acrylic sheet = (l * b * h)
                        = (15 * 10 * 0.6)
                          = 90 * 2
                         = 180 cm^3

Volume of middle portion = l * b * h
                          = (8.5 * 60 * 0.6)
                          = 306 cm^3


Mass of wood stand = Density of wood * volume of below surface 
                    = 1.18 * 180 + 306
                    = 573.48g = 0.573kg

so Force = m * g
         = 14.4 * 9.81
         = 141.12 N


Force = m * g * 0.4
      = 0.573 * 9.81 * 0.4
      = 2.24616 N 
   
Torque= r * F 
      = 0.3 * 2.24616
      = 0.6738Nm

Stall  Torque = T * factor of safety/g
             = 0.6738 * 1.5 / 9.81
              = 10.306 kg-cm
 
therefore, the required DC motor side shaft 10 rpm DC motor




Motor sizing for servo motor
-

Volume = (l*b*h)
 = 4*15*0.4
 = 24 cm^3

Mass = Density * volume
= 1.18 * 24
= 28.32g = 0.028kg

F= m * g
= 0.028 * 9.8
= 0.274N

Torque = r * F
= 15 * 0.27
= 4.2Nm

Stall Torque = T * factor of safety / g
= 4.2 * 1.5 * 9.81
= 0.6422 kg-cm 
 

therefore, the required servo motor  is tower Pro SG-90 



Battery sizing 
-
 
|Sl.no| Components name | Quantity | Current Required | Voltage required |
|-----|-----------------|----------|------------------|------------------| 
| 1 | Dc motor | 1 |300mA |12V|
| 2 | servo motor | 3 | 650mA | 5V |
| 3 | Aurdino | 1 | 100mA | 5V-12V |
    
  
Adapter sizing
-

Dc motor current required is = 300mA 

servo motor current required is (for 1 servo) = 650 mA

factor of safety = 1.2

total current = 650 + 300 * 3

               =2850 * 1.2
                
                = 3420 mA  
