

Welcome to the PC_Marine_Autopilot wiki!

The goal of this project will be to create a PC based Marine Autopilot. I have developed an auto pilot based on an Automation Direct Click PLC and it worked in certain conditions but was based on a PID routine which is fine for heavy sailboats and most power boats, but doesn’t work well for lighter, more high performance sailboats with fin keels.

A traditional PID control will work with heavy displacement boats to an "ok" level under many conditions. This autopilot control will have a PID component, and also a Fuzzy Logic control component as well for pilot control. I believe that a Fuzzy logic controller can exceed the performance of a PID controller in difficult conditions.

My intention is to be able to use standard PC hardware. A lower power, dual core laptop running Windows 10 should be more than adequate. The same common PC could also be used for navigation software, playing music, etc. You likely already have a laptop for your boat, if not you know you need one! ;-)

Current plans: The compass will consist of an Ethernet connected Arduino with a compass chip daughterboard. The Arduino will take care of the compass calibration and compensation.

The Rudder controller will consist of an Automation Direct Click PLC equipped with an Ethernet port. The PLC will have no, or minimal programming. Basically it will act as a $179 I/O block. It will be able to monitor rudder position via its analog inputs, switch a motor on and off for rudder movement and handle digital inputs and outputs for manual control functions - overrides and on/off functions. The goal is to use COTS items for the controls - Common, Off The Shelf items that don’t require soldering, etc. Plug it together, wire it up and it should work. If a part breaks, order another one. Everything should be able to run off 12 volts. A 12 to 24 volt converter will be used to power the 24 volt PLC. Modbus TCP via Ethernet will be used to connect the devices via a low cost switch. Cables will be standard Ethernet cords (do they get any cheaper or more common?). I’m not going to use WiFi. Its tempting, but not nearly as reliable as hardwired Ethernet. This needs to work, all of the time.

The rudder motor can be a reversible hydraulic pump, windshield wiper motor ( I understand the Dodge Ram pickup truck units work well), or an off the shelf electric actuator. Keep in mind you need to rig things up so you can remove the autopilot from service when not wanted. I’ll include a clutch enable output in the software. A hydraulic valve can switch out a hydraulic pump, de-tensioning a V belt can disconnect a wiper motor, disconnecting the linkage can remove an electric actuator.

I’m going to use standard software tools for the development. Microsoft Visual Studio Community (free) 2015 for right now with C# and Windows Forms. Very, very common, standard software that can run on the target platform (the laptop). Visual Studio 2017 apparently has some serious bugs at the moment. However that will likely be fixed in the next year.

My hope is that there are a lot of other C# programmers (its very much like Javascript, Java, etc) who will take this and create pull requests so this software can be further refined. I’m going to try and separate the control engine from the electrical interfaces so it will be easy to experiment with Fuzzy logic vs PID vs Enhanced PID vs AI pilot control routines.

All of this will be open source…​ I’m not trying to hide anything. I think we should be able to create an open source autopilot that can work under a variety of conditions and basically negate the need for any proprietary systems.

Dave



