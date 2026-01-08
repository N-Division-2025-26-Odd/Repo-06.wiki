# Motor Selection

##Mass of parts:

## 3D parts

1)Rudder 1  = 7.6g

2)Rudder 2 = 7.8g

3)Rudder link 1 = 1.14g

4)Rudder link 2 = 0.73g

5)Top accessory = 2g

6)Propeller = 12g

7)Top cover = 16.8g

8)Thrust housing = 75.75g

9)Thrust mount = 55g

10)Lift motor mount = 92.5g

total = 271.32g

## Foam board parts
1)Base = 14.5g

2)Support frame = 14.9g

3)Skirt base = 8g

4)Skirt tightener =0.9g

5)Stepper holder = 1.3g

total = 39.6g

## Electronics

1)ESC(x2) = 46g

2)ESP32 with expansion board = 29g

3)SG 90 Servo motor = 9g

4)Stepper motor with driver = 54g

5)Propeller = 8g

6)Neo 6M gps module = 50g

total = 196g

### Net total mass = 506.92g

Force = mg = 4.96N

With safety factor of 1.2

Net force = 5.95N

# X axis motor Selection

To move hovercraft forward at medium speed  thrust is needed is 0.3 x Weight

0.3 x 506.92= 101.4g or ~1N 

A2212 1000KV motor is suitable

# Y axis motor selection

Y axis motor should lift the entire model to hover, so thrust = 506.92 x 1.2 = 608.3g or 5.95N

A2212 2200KV motor provides suitable thrust/lift.

#Adapter Selection 
A2212 1000kv motor's max power is 150W and A2212 2200KV motor's max power is 270W

Total power needed = 420W

For 12v, current is 420/12 = 35A

Adapter required is 12V 40A 