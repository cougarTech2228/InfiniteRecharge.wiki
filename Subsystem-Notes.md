1. Drive base - perimeter defined, pneumatic wheels, 4 motors?, 2 CIM encoders
2. Acquisition - prototyped with what was in the shop - need 2 inch mecanums. CAD has shown that we will need an over the bumper gather that will work for floor and high load. 1 rotation motor with encoder, 1 roller motor, orientation pin cylinder
   a. Issues - rotary orientation needs to have 3 positions: top within the frame, mid - for upper load and bottom for floor.(floor needs to be float to bring cell in.
   b. Found from CAD that we need to go over the bumper.
3. Orientation/storage -  in process of making prototype. uses 1 motor with (encoder?)[prototype is using a snow blower motor because of the slow speed - is used would be nice to have a new snow blower motor with a hex shaft], pitch sensor, power cell present sensor at shooter[Adafruit has a IR cross beam sensor for $7 with a mounting hole], present sensor at storage entrance.
   a. Issues - how well we can load the storage plate
   b. Issues - Rotation motor - snow blower[fits under the plate] or motor with encoder[room issue]
4. Shooter - single wheel shooter - need to prototype this. CAD has shown that we need to lift the power cell from the storage plate - have a concept for this. Uses 2 motors on inertia wheel [requires PID], 1 motor to lift, 1 cylinder to engage lifter
   a. Issues - CAD has shown that we need to lift the power cell from the storage plate - have a concept need to prototype.
5. Climber - Using climber from last year[piston for vertical orientation and elevator for height]. Uses 1 motor for elevator, 1 motor for winch, 1 cylinder for vertical orientation.
   a. Issues - design has one try to climb - propose a rat-trap design to allow multiple tries.
6. Control panel rotate - Have a design to rotate the control panel. Uses 1 motor [with encoder?], 1 cylinder, 1 color sensor.
   a. Issues - This is delayed, not overlooked - Needs work on color sensor.