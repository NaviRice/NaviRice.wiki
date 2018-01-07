#Just for reference (will clean up later)

We need to power 3 things:

Monitor (needs 19v at approx 3.5 amps)

Laptop (needs 19v at approx 2.5 amps, we can run without powering because it has a battery)

Kinect (needs 12v at approx 2.5 amps)

#General idea:

Car power (11-14 volts, unstable) -> 19v15a boost -> 19v required things

19v->12v10a buck ->12v required things


#In detail:

???car??? -> fuse -> switch-> xt60f -> xt60m -> 19vboost -> multiple xt30f

xt30m -> monitor power cable -> monitor

xt30m -> laptop cable -> laptop

xt30m -> 12vbuck -> multiple jst females

jst male -> kinect adaptor (in case because I wanted it to look nice)

JST might have been a bad idea, since they really can only do 5 amps, but the kinect only does 2.5.

xt60 can handle 60 amps, xt30 can do 30, so no issues there. We will draw (a lot) less than 25amps from the car. 
Probably max out at 10 amps.

#So pretty much this:

All power sources are female connectors

All power sinks are male

Car power : xt60

19v regulated : xt30

12v regulated : jst

Keep in mind that m/f is based on metal bits, not the connector housing.


#Images

Modified kinect adapter with added JST male
![](https://i.imgur.com/ctwAlyY.jpg)

Kinect adapter, 12v buck being tested
![](https://i.imgur.com/dYgyQmz.jpg)

