UDP feedback transmit packets per second from ESP32-S2 USB to LinuxCNC Host.
1150pps at 1ms tick rate.
The drops seen in throughput are motor direction changes or stopped jogging during manual moves.

S2 being single core - Encoder interrupts are impacted somewhat by this rate. This is just a test to confirm that it's possible and stable over both USB and Ethernet.

![image](https://github.com/wezhunter/ESP32_LinuxCNC_MotionController_RealTime/assets/2115751/72777f14-53a2-47f9-be28-247527d1af27)
