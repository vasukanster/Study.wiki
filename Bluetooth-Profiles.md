## HFP (Hands‐Free Profile)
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

## A2DP (Advanced Audio Distribution Profile)
* The term advanced audio should be distingushed from bluetooth audio which indicates distribution of narrow band voice on SCO channels.
* A typical usage cases is the streaming of music content from a sterio music player to headphones or speakers. The audio data is compressed in a proper format for efficient use of the limited BW.

![image](https://github.com/user-attachments/assets/e80b43f0-18af-412c-90d4-710109188321)

* The A2DP focus on audio streaming, while the video distribution profile (VDP) specifies video streaming. Devices may support remote control features by implementing both A2DP and control profile (AVRCP).
* A2DP is dependent upon the generic access profile(GAP) as well as the generic audio/video distribution profile (GAVDP) which defines the procedures required to setup an audio/video streaming.

![image](https://github.com/user-attachments/assets/fe70c4ac-f0c1-42b8-817b-6a1dccbe3b0a)

![image](https://github.com/user-attachments/assets/02772ba6-97f3-4e41-aebf-3c49dfd8578a)

* One streaming connection is established and start streaming procedure in GAVDP is executed, both SRC and SNK are in the streaming state, in which the SRC(SNK) is ready to send(recieve) audio stream.
* The SRC uses the send audio stream procedure to send audio data to the SNK
* In the send audio stream procedure, the SRC shall, if needed, encode the data into a selected format int he signalling session. Then, the application layer of the SRC shall adapt the encoded data into the defined media payload format. The frame of encoded audio data is adapter to the defined payload format.
* The AVDTP entity of the SNK shall recieve the stream data from the transport channel using the selected encoder.
* When a device wishes to start streaming of audio content, the device firstly needs to set up a streaming connection. During such setup procedure, the devices select the most suitable audio streaming parameters. There are two kinds of sessions configured: one is an application service capability and the other is transport service capability.
* The application service capability for A2DP consists of audio codec capability and content protection capability. Requirements for audio codec interoperability and details of codec parameters such as mode, sampling, and bitrate.

![image](https://github.com/user-attachments/assets/24e29fd9-772d-4aa9-9035-994563222e59)

* The supported mandatory codecs are:
1. SBC
1. MPEG-1, 2 Audio
1. MPEG-2, 4 AAC
1. ATRAC Family
* The A2DP mandates low complexity subband code (SBC) to ensure the interoperability. The device shall implement a SBC encoder when the device is the SRC, and a SBC decoder when the device is the SNK.

### Audio Streaming Set Up

![image](https://github.com/user-attachments/assets/2b07fa65-ff4a-4982-a55d-a5cd2a01eef4)

### Audio Streaming

![image](https://github.com/user-attachments/assets/e8fd0002-18de-4392-8347-2295fde407ce)



### Ref:
https://www.bluetooth.com/specifications/specs/hands-free-profile-1-8/

https://www.bluetooth.org/DocMan/handlers/DownloadDoc.ashx?doc_id=489628

https://www.bluetooth.org/DocMan/handlers/DownloadDoc.ashx?doc_id=544797