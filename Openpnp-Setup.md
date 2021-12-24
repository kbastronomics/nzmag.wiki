To configure the Delraprintr Nozzle Magazine first be sure to follow the setup instructions [Here](https://www.deltaprintr.com/docs/smt-nozzle-magazine/)

# **Configure the Nozzle Magazine Controller**

## **Configuring the GcodeDriver**

First add a new **GcodeDriver** by clicking the "+" and giving it a name

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_2-07-18.jpg)

In the **Properties/Name ** Box enter the name for the Driver. The example is "_Nozzle Magazine_"
For the **Serial Port** choose the appropriate port and choose a speed of _115200_

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-36-53.jpg)

In the **Driver Settings** tab you can test commination's by clicking the **Detect Firmware** button.   You should see something similar to below

`FIRMWARE_NAME:Nozzle Magazine 0.0.6b (Github) SOURCE_CODE_URL:https://github.com/kbastronomics/nzmag PROTOCOL_VERSION:1.0 MACHINE_TYPE:Deltaprintr nozzle magazine (large) NOZZLE_COUNT:20 CONTROL_BOARD:ADAFRUIT_METRO_M0_EXPRESS MOTOR_DRIVE:DRV8871`

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-37-36.jpg)

Now we start setting up all the GCODE/REGEX options
Under the **Head Mountable Default** for setting **COMMAND_CONFIRM_REGEX** enter "**!OK**" as shown

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-37-58.jpg)

Next is **COMMAND_ERROR_REGEX** enter "**!ERROR**" as shown

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-38-22.jpg)

Now we setup the initialization settings with the following in the **CONNECT_COMMAND**

```
M220 S1000 A0 B0 ; Speed 1000, Acceleration 0, Brake 0
M805 ; Start in the closed position
```
![]( https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-38-46.jpg)

For the **HOME_COMMAND** use as shown 
```
M805 ; HOME POSITION IS CLOSED
```

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-39-10.jpg)

**HOME_COMPLETE_REGEX** use as shown
```
!OK
```

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-39-30.jpg)


# **Configure the Nozzle Magazine Actuator**


## **Back to the Gcodedriver to Finsish**

The Default setting are now completed,  So now change the **Head Mountable** to your Actuator (**_Nozzle Magazine_** in the sample)
and set the **ACTUATE_BOOLEAN_COMMAND**

```
{True:M804}{False:M805}
```
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-40-17.jpg)

Move to the **ACTUATOR_NOZZLE_COMMAND** setting and put in
```
M114
````
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-40-38.jpg)

**ACTUATOR_READ_REGEX** is the last one to setup

```
(?<Value>\w+)
```
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-40-59.jpg)

Be sure to click apply to save your work




## **Configure the Nozzle Actuator**

![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-41-54.jpg)


## **Testing the Actuator**
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-42-12.jpg)
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-42-32.jpg)
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-42-56.jpg)
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-43-19.jpg)
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-43-40.jpg)
![](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-44-32.jpg)

![Checking LOG](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_1-44-57.jpg)

Too see the Nozzle Magazine and Controller in action on my test system check this out

[![youtube](https://github.com/kbastronomics/nzmag/blob/main/images/2021-12-24_3-32-30.jpg)](https://youtu.be/hXowp3Mkohg "Click to Watch!")
