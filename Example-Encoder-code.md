            int rfpos = rightFront.getCurrentPosition();
            telemetry.addData("Encoder Position", rfpos);
            if (lfpos < 14193 - 280) {
                leftBack.setPower(leftback);
                rightBack.setPower(rightback);
                leftFront.setPower(leftfront);
                rightFront.setPower(rightfront);
            } else {
                leftBack.setPower(0);
                rightBack.setPower(0);
                leftFront.setPower(0);
                rightFront.setPower(0);
            }

This code reads the right front wheel's encoder and sets its value as an integer. It then checks that the value is less than 14193 - 280, because we want to move this far. 14193 is the distance in clicks, and 280 is used for correction, because our robot always moved an extra 280. So, the robot will move a distance of 14193 clicks (about 12 feet) and stop.