![image](https://github.com/user-attachments/assets/f4601846-3cf0-4a38-96c0-1f194bb40bbe)
1) An implementation of the Hands Free Profile typically enables a handset, or an embedded handsfree unit to connect, wirelessly to a cellular phone for the purpose of acting as the cellular phones audio input and output mechanism and allowing telephony functions to be performed without access to the actual phone.
2) HFP is dependent upon both the serial port profile (SPP) and generic access profile (GAP).
![image](https://github.com/user-attachments/assets/7d74b255-e4a1-4c64-8e34-11fcde64670f)

SCO-Synchronous connection AG-Audio Gateway LMP-Link Manager Protocol RFCOMM-Virtual Serial Port

	Incoming Call: Phone network ===> AG
	Outgoing Call: AG ===> Phone Network

![image](https://github.com/user-attachments/assets/89bd7549-c200-4795-a09b-dde0fa8e5683)

3) The baseband, LMP, L2CAP are the OSI Layer 1&2 of BT
4) RFCOMM is the bluetooth serial emulation protocol
5) SDP if the bluetooth service discovery protocol
6) The audio port emulation is the entity emulating the audio port on the audio gateway, and the audio driver is the driver software is the Hands-free Unit.
7) Audio Gateway (AG): This is the device that is the gateway of the audio, both for input and output. Typical devices acting as audio gateway are cellular phone.
8) Hands-Free unit (HF): This is the device acting as the audio Gateway to remote audio input and output mechanism. It also provides some remote control means.
9) Between the Hands-Free unit and the Audio Gateway, only one audio connection per service level connection at a time is supported.
10) A valid speech data shall exist on the synchronous connection in both directions after the audio connection is established.
11) Whenever an audio connection exists, a related service level connection shall also exist.
12) The presence of a service level connection shall not imply that an audio connection exist.
13) The serial port emulation is used to transport the user data including modem control signals and AT command from the Hands-Free unit to the audio gateway. The AT commands are parsed by the audio gateway and responses are sent to the Hands-Free unit via the Bluetooth serial port connection.
14) If the HF determines that the service level connection was disconnected due to a link supervision timeout, then the HF may execute the service level connection establishment procedure.
15) The disconnection of a service level connection shall result in the immediate removal of the corresponding RFCOMM data link channel between the HF and the AG. Also an existing audio connection has to be removed as a consequence of the removal of the service level connection.
16) The AT+CMER command enables the "Registration status update" function in the AG.
17) The AT+BIA command allows the HF to deactivate/reactivate individual indicators.

![image](https://github.com/user-attachments/assets/4112b02a-2ff5-4ca4-9624-adfe15333f00)

18) When the CMER function is enabled and the registration status indicators has not been deactivated by the AT+BIA command, the AG shall send the +CIEV unsolicited result code with the corresponding service indicators and value whenever the AG's registration status changes. The HF shall be capable of interpreting the information provided by the +CIEV result code to determine the service availability status.
19) Below is the sequence for Answering an incoming call (In-Band Ringtone)

![image](https://github.com/user-attachments/assets/c183ae95-bfa8-463f-b974-7bfe2573a294)

### AT commands Summary
	-> AT+BLDN(Bluetooth Last Dialed Number)
	-> AT+BVRA(Bluetooth Voice Registration Activation)
	-> AT+BIA(Bluetooth Indicators Activation)
	-> AT+BRSF(Bluetooth Retrieve Supported Features)
	-> AT+NREC(Noise Reduction and Echo Cancelling)
	-> AT+VGM(Gain of Microphone)
	-> AT+VGS(Gain of Speaker)
	-> AT+BSIR(Bluetooth Setting of In-Band Ring Tone)
	-> AT+BTRH(Bluetooth Response and hold Features)
	-> AT+BCC(Bluetooth Codec Connection)
	-> AT+BCS(Bluetooth Codec Selection)
	-> AT+BAC(Bluetooth Available Codecs)
	-> AT+BIND(Bluetooth HF supported indicators)
	-> AT+BIEV(Bluetooth HF Indicators Features)

### Ref:
https://www.bluetooth.com/specifications/specs/hands-free-profile-1-8/

https://www.bluetooth.org/DocMan/handlers/DownloadDoc.ashx?doc_id=489628