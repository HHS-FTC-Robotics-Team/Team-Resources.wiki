# How to Configure Two REV Hubs with Sensors

This tutorial will cover how to connect and configure two REV Hubs together, which is useful for expanding the number of sensors and motors available to a robot. It will also cover the code used to test sensors on the two REV Hubs.

# Step 1: Hardware Connections

Step 1a: Changing REV Hub Addresses

In order for the REV Hubs to be compatible, they must be set to different addresses. To determine the address of a REV Hub, connect the robot controller phone to the Hub and create a new configuration file. Once the file is activated, the LED on the REV Hub should display a long green light and then short blue lights. The number of the blue blinks corresponds to the address of the robot (by default, the REV Hub should have an address of 2). (For more on LED Blink Codes, see pages 15 & 16 of the [REV Robotics Expansion Hub Guide](http://www.revrobotics.com/content/docs/REV-31-1153-GS.pdf).) To change the address of the REV Hubs, select "Settings" and then "Advanced Settings" from the dropdown on the driver station phone. Select "Expansion Hub Address Change" and then select a new address for the Expansion Hub. Make sure that the two Hubs have distinct addresses before proceeding.

Step 1b: Physical Connections

Use a 3-pin JST PH cable to connect the ports labeled "RS485" on the REV Hubs. Next use, a XT30 cable to connect the power port of one Hub to the power port of the other. Also, connect a 12V battery to the unused power port on one of the Hubs. Connect the robot controller phone to one of the REV Hubs using a USB Type A male to type mini-B male cable and a Micro USB OTG adapter. For this tutorial, the program tests a REV Robotics Color Sensor V3 and a REV Robotic Touch Sensor. Connect the color sensor to the 12C bus 0 on one REV Hub. Connect the touch sensor to the Digital "0-1" port on the other Hub. 

# Step 2: Configure Hardware Using Driver Station

Once (1) the two REV Hubs and the robot controller phone are connected and (2) the driver controller phone and robot station phone are connected, create a new  configuration file. The phone will only list one Expansion Hub (the one connected to the robot controller phone). However, once this REV Hub is clicked, the phone should detect both Expansion Hubs. Click on each REV Hub, configuring the connected sensor. (The touch sensor should be set to port 1, and it should be type "Digital Device.") Once the configuration is saved and activated successfully, both Hubs should show their addresses, each displaying both green and blue lights. For more information on joining and configuring REV Hubs, see ["Using Two Expansion Hubs" by FTC Engineering](https://github.com/ftctechnh/ftc_app/wiki/Using-Two-Expansion-Hubs). 

# Step 3: Upload Code & Test

The code used was adapted from [SampleColorTest.java](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/teamcode/SampleColorSensor.java) and [SampleTouchSensor.java](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/teamcode/SampleTouchSensor.java), both found in the "teamcode" folder of HHS-FTC-Robotics-Team's Team-Resources "Code" page. To see the full java program, see [DoubleRevHubSensorTest.java](https://github.com/HHS-FTC-Robotics-Team/Team-Resources/blob/master/teamcode/DoubleRevHubSensorTest.java).

```java
@TeleOp(name = "Sensor: MR Color", group = "Sensor")

public class TestDoubleDistance2 extends LinearOpMode {

  ColorSensor colorSensor;    // Hardware Device Object
  DigitalChannel digitalTouch;  // Hardware Device Object
```
The code above uses the program name "TestDoubleDistance2" and declares our sensor types.

```java
@Override
  public void runOpMode() {
      
    // get a reference to our digitalTouch object.
    digitalTouch = hardwareMap.get(DigitalChannel.class, "sensor_digital");
    // get a reference to our ColorSensor object.
    colorSensor = hardwareMap.get(ColorSensor.class, "sensor_range");
```
This code declares sensor names, which are used in the configuration file. 

The rest of the code essentially uses sensor input to produce a variety of outputs, including the RGB values of the color detected and whether the touch sensor is pressed or not. When writing code, make sure that the correct sensor type is declared and that all errors are corrected.

You are now ready to use two Expansion Hubs with your robot. Congratulations!



Wiki Page By: Anish Aradhey