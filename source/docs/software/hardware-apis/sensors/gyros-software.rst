.. include:: <isonum.txt>

# Gyroscopes - Software

.. note:: This section covers gyros in software.  For a hardware guide to gyros, see :ref:`docs/hardware/sensors/gyros-hardware:Gyroscopes - Hardware`.

A gyroscope, or "gyro," is an angular rate sensor typically used in robotics to measure and/or stabilize robot headings.  WPILib natively provides support for Systemcore's onboard IMU through the ``OnboardIMU`` class.

There are getters for the current angular rate and heading and functions for zeroing the current heading and calibrating the gyro.

.. note:: It is crucial that the robot remain stationary while calibrating a gyro.

## Onboard IMU

Systemcore includes an onboard :term:`IMU`, used through the ``OnboardIMU`` class. Pass the orientation that Systemcore is mounted in to the constructor:

.. tab-set-code::

    .. rli:: https://raw.githubusercontent.com/wpilibsuite/allwpilib/v2027.0.0-alpha-8/wpilibjExamples/src/main/java/org/wpilib/snippets/onboardimu/Robot.java
        :language: java
        :lines: 16-17

    .. rli:: https://raw.githubusercontent.com/wpilibsuite/allwpilib/v2027.0.0-alpha-8/wpilibcExamples/src/main/cpp/snippets/OnboardIMU/cpp/Robot.cpp
        :language: c++
        :lines: 37-38

## ADIS16448

.. note:: Systemcore does not support the ADIS16448 IMU.

## ADIS16470

.. note:: Systemcore does not support the ADIS16470 IMU.

## ADXRS450_Gyro

.. note:: Systemcore does not support the ADXRS450 gyro.

## AnalogGyro

.. note:: Systemcore does not support analog gyros.

## navX

See the [Studica documentation](https://learn.studica.com/docs/frc/intro) for using the navX.

## Pigeon 2

See the [CTR Electronics Phoenix 6 documentation](https://v6.docs.ctr-electronics.com/en/stable/index.html) for using the Pigeon 2.

## Boron Canandgyro

See the [Redux Robotics documentation](https://docs.reduxrobotics.com/canandgyro/) for using the Canandgyro.

## Using gyros in code

.. note:: As gyros measure rate rather than position, position is inferred by integrating (adding up) the rate signal to get the total change in angle.  Thus, gyro angle measurements are always relative to some arbitrary zero angle (determined by the angle of the gyro when either the robot was turned on or a zeroing method was called), and are also subject to accumulated errors (called "drift") that increase in magnitude the longer the gyro is used.  The amount of drift varies with the type of gyro.

Gyros are extremely useful in FRC for both measuring and controlling robot heading.  Since FRC matches are generally short, total gyro drift over the course of an FRC match tends to be manageably small (on the order of a couple of degrees for a good-quality gyro).  Moreover, not all useful gyro applications require the absolute heading measurement to remain accurate over the course of the entire match.

### Displaying the robot heading on the dashboard

To view the robot heading on a dashboard, record the heading value with a Telemetry call and add a widget for that value to your :doc:`dashboard </docs/software/dashboards/dashboard-intro>`.  This can be helpful for viewing the robot heading when sight lines to the robot are obscured.

### Stabilizing heading while driving

A very common use for a gyro is to stabilize robot heading while driving, so that the robot drives straight.  This is especially important for holonomic drives such as mecanum and swerve, but is extremely useful for tank drives as well.

This is typically achieved by closing a PID controller on either the turn rate or the heading, and piping the output of the loop to one's turning control (for a tank drive, this would be a speed differential between the two sides of the drive).

.. warning:: Like with all control loops, users should be careful to ensure that the sensor direction and the turning direction are consistent.  If they are not, the loop will be unstable and the robot will turn wildly.

#### Example: Driving straight using heading

The following example, from the Gyro example project, holds the robot's heading at a setpoint with a simple P loop closed on the heading while driving with a joystick:

.. tab-set-code::

    .. rli:: https://raw.githubusercontent.com/wpilibsuite/allwpilib/v2027.0.0-alpha-8/wpilibjExamples/src/main/java/org/wpilib/examples/gyro/Robot.java
        :language: java
        :lines: 19-20, 32, 48-51

    .. rli:: https://raw.githubusercontent.com/wpilibsuite/allwpilib/v2027.0.0-alpha-8/wpilibcExamples/src/main/cpp/examples/Gyro/cpp/Robot.cpp
        :language: c++
        :lines: 32-36, 39-40, 54

    .. rli:: https://raw.githubusercontent.com/robotpy/mostrobotpy/2027.0.0a8/examples/robot/Gyro/robot.py
        :language: python
        :lines: 21-22, 36, 45-51

More-advanced implementations can use a more-complicated control loop.  When closing the loop on the heading for heading stabilization, PD loops are particularly effective.  When closing the loop on the turn rate instead, PI loops are particularly effective.

### Turning to a set heading

Another common and highly-useful application for a gyro is turning a robot to face a specified direction.  This can be a component of an autonomous driving routine, or can be used during teleoperated control to help align a robot with field elements.

Much like with heading stabilization, this is often accomplished with a PID loop - unlike with stabilization, however, the loop can only be closed on the heading.

As before, more-advanced implementations can use more-complicated control loops.

.. note:: Turn-to-angle loops can be tricky to tune correctly due to static friction in the drivetrain, especially if a simple P loop is used.  There are a number of ways to account for this; one of the most common/effective is to add a "minimum output" to the output of the control loop.  Another effective strategy is to cascade to well-tuned velocity controllers on each side of the drive.
