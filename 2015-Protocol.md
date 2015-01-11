The new 2015 Driver Station protocol is still UDP based, but packets are much smaller. More than just 2 types of packets exist now.

## Tested Conditions on 1/10/15
- Windows 8.1
- Team 178
- Timezone EST, no Daylight Savings
- No joysticks or custom HID

## Client to roboRIO

### General Packet
**Sent every**: 0.02s (50 Hz)  
**Sends to port**: 1110  
**Length**: 6 bytes (Appears to be with Example Java Project)  
**Bytes**:
- 1-2: Ping
- 3: Unknown. `01` with tested conditions.
- 4: Control byte
 - `00` when Driver Stations starts. Probably means disabled.
 - `04` during TeleOperated.
 - `06` during Autonomous.
 - `05` during Test.
 - `80` during Emergency Stop
- 5: Unknown
 - `10` during normal conditions
 - `14` during *Reboot Robot Code* and until next roboRIO response
 - `18` during *Reboot roboRIO* and until next roboRIO response
- 6: Unknown. `00` with tested conditions.

### Connected Packet
Appears to be sent twice after the first roboRIO response and after a roboRIO reboot finished packet.  
**Length**: 27 bytes (Appears to be with Example Java Project)  
**Bytes**:
- 1-2: Ping
- 14-27: timezone in ASCII (`EST5EDT` during testing)

## roboRIO to Client

### General Packet
**Sends to port**: 1150  
**Length**: 8 bytes (Appears to be with Example Java Project)  
**Bytes**:
- 1-2: Pong
- 3: Unknown. `01` with tested conditions.
- 4: Echo/confirmation of control byte.
- 5: Unknown. `31` and occasionally `30` with tested conditions. 
- 6: XX in XX.YY for battery voltage in hex (ex: 10 of 10.38)
- 7: YY in XX.YY for battery voltage in hex (ex: 38 of 10.38)
- 8: Unknown. `00` with tested conditions.

### Expanded Packet
Every second (or every 50th packet), the roboRIO will send a larger packet with more information.  
**Sent every**: 1s (1 Hz)  
**Length**: 43 bytes (Appears to be with Example Java Project)  
**Bytes**
- 1-8: Information from general packet

### roboRIO Reboot Finished Packet
Sent once after a reboot  
**Length**: 18 bytes (Appears to be with Example Java Project)  
**Bytes**:
- 1-2: Pong
- 3: Unknown. `01` with tested conditions.