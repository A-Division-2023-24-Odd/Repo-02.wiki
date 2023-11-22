1.MOTOR SIZING
*DIMENSIONS OF RACK

 Length = 22cm
 
 Breadth = 1.5cm

 Height = 1.1cm

 Volume(1) = Length*Breadth*Height
           = 22*1.5*1.1
           = 36.3 cubic centimeter
           = 36.3*10^-6cubic meter


*DIMENSIONS OF PINION

 Radius = 1.5cm

 Volume(2) = 4/3*3.14*(1.5)^3
           = 14.13 cubic centimeter
           = 14.13*10^-6 cubic meter

Volume = Volume(1) + Volume(2)
       = 36.3*10^-6 + 14.13*10^-6
       = 50.430*10^-6 cubic meter


*Mass,m = rho*volume
  
rho = 550 kgm^-3

m = 550*50.430*10^-6
  = 277936.5*10^-6
  = 0.0277kg


*Force, F = mu*m*g
  
 mu = 0.8 
  
 g  = 9.81m/s^2

 F = 0.8*0.0277*9.81
   = 0.2177N

*Torque, T = F*r
   
 r = 22cm

 T = 0.2177*22
   = 4.7894 kgcm

Safety factor = 1.5

T = 4.7894*1.5
  = 7.1833 kgcm
  = 7.1833/2
  = 3.59~3.6

Therefore,the size of DC mlotor required is 60 rpm.





2.ADAPTER SIZING
 
<img width="521" alt="image" src="https://github.com/A-Division-2023-24-Odd/Repo-02/assets/146001586/47ec5cd6-c854-48b4-965f-5e64532c0166">


 
We require 2 DC motor 

 therefore, 300*2 = 600mA @ 12V

 (100+80+2+30)ma = 212mA @ 5V

 Safety factor = 1.2

 therefore, 600*1.2 = 720mA @ 12V
            212*1.2 = 254mA @ 5V

 
Therefore adapter of 1A and 12V and 1A and 5V is required.
                      

 
 

