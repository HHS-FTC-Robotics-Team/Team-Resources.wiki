           `int rfpos = rightFront.getCurrentPosition();
            telemetry.addData("Encoder Position", rfpos);
            if (lfpos < -14193 - 280) {
                leftBack.setPower(0);
                rightBack.setPower(0);
                leftFront.setPower(0);
                rightFront.setPower(0);
            } else {
                leftBack.setPower(leftback);
                rightBack.setPower(rightback);
                leftFront.setPower(leftfront);
                rightFront.setPower(rightfront);
            }'