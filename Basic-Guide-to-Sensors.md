### Sensors are easy peasy to use
I'll walk through the FullSensorTest file, and explain how code for the touch, color, and distance sensors work.

    package org.firstinspires.ftc.teamcode;

    // opmode stuff
    import com.qualcomm.robotcore.eventloop.opmode.Disabled;
    import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
    import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
    // for color
    import android.app.Activity;
    import android.graphics.Color;
    import android.view.View;
    import com.qualcomm.robotcore.hardware.ColorSensor;
    // distance
    import com.qualcomm.hardware.rev.Rev2mDistanceSensor;
    import com.qualcomm.robotcore.hardware.DistanceSensor;
    import org.firstinspires.ftc.robotcore.external.navigation.DistanceUnit;
    // touch
    import com.qualcomm.robotcore.hardware.DigitalChannel;

Here's a whole bunch of import stuff. This is important because it is. The imports are sorted by which sensor uses them. Make sure to import the opmode stuff and the imports for the sensor(s) you're using.


    @TeleOp(name = "Full Sensor Test", group = "Sensor")

    public class FullSensorTest extends LinearOpMode {

      ColorSensor colorSensor;
      DigitalChannel digitalTouch;
      DistanceSensor sensorRange;

In the TeleOp, we start by creating a new object for each sensor type.

    @Override
    public void runOpMode() {

      // get a reference to our sensors
      colorSensor = hardwareMap.get(ColorSensor.class, "sensor_color");
      sensorRange = hardwareMap.get(DistanceSensor.class, "sensor_range");
      digitalTouch = hardwareMap.get(DigitalChannel.class, "sensor_digital");

      // set the digital channel to input (for touch sensor)
      digitalTouch.setMode(DigitalChannel.Mode.INPUT)
      // turn on color sensor
      colorSensor.enableLed(true);

In the runOpMode, we set each object to reference the actual sensor hooked up to the robot. The name of the sensor in the second argument of hardwareMap.get should match the name of the sensor in the phone configuration.
For the touch sensor, we need set the digital channel to input.
For the color sensor, we need to turn it on.
The distance sensor doesn't need anything fancy.

    waitForStart();
    while (opModeIsActive()) {

      telemetry.addData("Clear", colorSensor.alpha());
      telemetry.addData("Red  ", colorSensor.red());
      telemetry.addData("Green", colorSensor.green());
      telemetry.addData("Blue ", colorSensor.blue());

      telemetry.addData("deviceName",sensorRange.getDeviceName() );
      telemetry.addData("range", String.format("%.01f mm", sensorRange.getDistance(DistanceUnit.MM)));
      telemetry.addData("range", String.format("%.01f cm", sensorRange.getDistance(DistanceUnit.CM)));
      telemetry.addData("range", String.format("%.01f m", sensorRange.getDistance(DistanceUnit.METER)));
      telemetry.addData("range", String.format("%.01f in", sensorRange.getDistance(DistanceUnit.INCH)));

      if (digitalTouch.getState() == true) {
          telemetry.addData("Digital Touch", "Is Not Pressed");
      } else {
          telemetry.addData("Digital Touch", "Is Pressed");
      }

      telemetry.update();

Now, while the op mode is active, we output the values of the sensors to the console. For the color sensor, its RGB values are read. For the distance sensor, distance is read in millimeters, centimeters, meters, and inches. For the touch sensor, its state is read.