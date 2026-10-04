# Configuration
## Configuration File
You must configure in $PACKETRUSHER/config/[config.yml](https://github.com/HewlettPackard/PacketRusher/blob/main/config/config.yml) the parameters that'll be used by your simulated UE(s) and gNodeB(s) prior to running PacketRusher.

### gNodeB Configuration:
* controlif: IP and Port for N2 interface for gNodeB. PacketRusher will use IP and Port to communicates with AMF and receive NAS/NGAP packets from AMF via SCTP socket. It's usually your machine's ip. Change depending on your environment.
* dataif: IP and Port for N3 interface for gNodeB. PacketRusher will use IP and Port to communicates with UPF and receive GTP packets from UPF via UDP socket. It's usually your machine's ip. Change depending on your environment.
* plmnlist: contains MCC (Mobile Country Code value)/ MNC (Mobile Network Code), TAC (Tracking Area Code) and gnbid information. These information must be consistent with 5G Core, AMF and UE's configuration.
* gnbidlength, cellid (optional, under plmnlist): the width of the gNB ID in bits (22 to 32, default 24), and the cell suffix filling the remaining bits of the 36-bit NR cell identity (default 0).
* slicesupportlist: The list of slices supported by this gNodeB by tracking area. It's usually the slice that you will want to connect in the 5G Core. sd field is optional.

With several gNodeBs (`--dedicatedGnb`, `--number-of-gnbs`, handovers), each following gNodeB uses the next gNB ID and the next IP addresses on N2 and N3: add these addresses to the interface beforehand.

### UE Configuration:

* msin: MSIN number of the UE. If your UE's SUPI is `imsi-999700000000120`, then MSIN will be "0000000120", MCC = "999" and MNC = "70". The MCC and MNC must be included in hplmn field.
* key: Permanent Subscription Key. This is the key that must have been provisioned for the UE. This field is used for authentication of UE. Currently the PacketRushers only supports 5G-AKA authentication method.
* opc: Operator Code Value. This is the opc that must have been provisioned for the UE. This field is used for authentication of UE. The usage of an op is not yet supported.
* amf: Authentication Management Field (AMF). This is the AMF value that must have been configured for the UE. This field is used for authentication of UE.
* sqn: Sequence Number. The default value will work in the basics case, e.g, registration of UE. If you want to trigger resynchronization of Sequence Number (SQN) in authentication process with 5GC, try to change this value.
* dnn: refers information about PDU Session. In this case, specifies the data network for the PDU Session and can be used for SMF/UPF selection.
* hplmn: the MCC and MNC part of IMSI information for the UE.
* routingindicator, protectionScheme, homeNetworkPublicKey, homeNetworkPublicKeyID: how the UE conceals its identity (SUCI). protectionScheme is 0 for the Null-scheme (default), 1 for Profile A (X25519) and 2 for Profile B (P-256); the public key and its ID are those of the home network and are ignored with the Null-scheme.
* integrity, ciphering: the security algorithms (nia0-3, nea0-3) the UE advertises to the AMF.
* pdusessiontype (optional): `IPv4` (default), `IPv6` or `IPv4v6`. See the [Usage guide](https://github.com/HewlettPackard/PacketRusher/wiki/Usage#ipv6-and-dual-stack-pdu-sessions).
* tunnelmtu (optional): MTU of the UE's tunnel interface; 0 (default) derives it from the N3 interface MTU.
* snssai: refers information about PDU Session. In this case, specifies the slice for the PDU Session and can be used for SMF/UPF selection. sd field is optional.

### AMF Configuration:

`amfif` is a list: every gNodeB connects to each AMF of the list.

* ip: The AMF's IP Address on N2.
* port: The AMF N2 endpoint's port, the default is 38412.

### Logs:

* level: 2 or less logs errors only, 3 adds warnings, 4 (default) information and 5 debugging.

## Configuration example
Here is an example of PacketRusher configuration for the following setup:

- 5G SA Core Network
- MCC is 999, MNC is 70
- Default slice is SST 01 SD 000001 (Slice N°01-000001)

### AMF/UPF Configuration
In this 5G Core under test, N2 and N3 are the same network:
|Network Function|NETWORK NAME|IP ADDRESS   |
|----------------|------------|-------------|
|AMF             |N2          |192.168.11.30|
|UPF             |N3          |192.168.11.31|

### gNodeB
|                |INTERFACE NAME|NETWORK NAME|IP ADDRESS   |
|----------------|--------------|------------|-------------|
|gNodeB          |controlif     |N2          |192.168.11.13|
|gNodeB          |dataif        |N3          |192.168.11.13|

In this setup, PacketRusher's gNodeB uses the same IP/network to reach both AMF and UPF.   
The IP specified in controlif should be able to reach AMF's N2 interface, and the IP specified in dataif should be able to access UPF's N3 data interface.

### UE
In this setup, we assume the following SUPI (imsi-999700000000120) was provisioned in the 5G Core:

|Device                |MCC|MNC|MSIN|KEY|OPC|AMF|SQN|
|---|---|--|----------|--------------------------------|--------------------------------|----|--------|
|UE0|999|70|0000000120|00112233445566778899AABBCCDDEEFF|00112233445566778899AABBCCDDEEFF|8000|00000000|

If you are running PacketRusher with `multi-ue -n 5`, then you shall have 5 UEs provisioned with exactly the same provisioning information, but with their MSIN being sequential from 0000000120 to 0000000124:
|Device                |MCC|MNC|MSIN|KEY|OPC|AMF|SQN|
|---|---|--|----------|--------------------------------|--------------------------------|----|--------|
|UE0|999|70|0000000120|00112233445566778899AABBCCDDEEFF|00112233445566778899AABBCCDDEEFF|8000|00000000|
|UE1|999|70|0000000121|00112233445566778899AABBCCDDEEFF|00112233445566778899AABBCCDDEEFF|8000|00000000|
|UE2|999|70|0000000122|00112233445566778899AABBCCDDEEFF|00112233445566778899AABBCCDDEEFF|8000|00000000|
|UE3|999|70|0000000123|00112233445566778899AABBCCDDEEFF|00112233445566778899AABBCCDDEEFF|8000|00000000|
|UE4|999|70|0000000124|00112233445566778899AABBCCDDEEFF|00112233445566778899AABBCCDDEEFF|8000|00000000|

### YAML Example
```yaml
# PacketRusher Simulated gNodeB Configuration
gnodeb:
  # IP Address on the N2 Interface (e.g. used between the gNodeB and the AMF)
  controlif:
    ip: "127.0.0.1"
    port: 9487

  # IP Address on the N3 Interface (e.g. used between the gNodeB and the UPF)
  dataif:
    ip: "127.0.0.1"
    port: 2152

  # gNodeB's Identity
  plmnlist:
    mcc: "999"
    mnc: "70"
    tac: "000001"
    # gNB ID width in bits (22-32); cellid fills the rest of the 36-bit NR cell identity.
    gnbidlength: 24
    cellid: 0
    gnbid: "000008"

  # gNodeB's Supported Slices
  slicesupportlist:
    sst: "01"
    sd: "000001" # optional, can be removed if not used

# PacketRusher Simulated UE Configuration
ue:
  # UE's Identity, frequently called IMSI in 4G and before
  # IMSI format is "<mcc><mnc><msin>"
  # In 5G, the SUPI of the UE will be "imsi-<mcc><mnc><msin>""
  # With default configuration, SUPI will be imsi-999700000000120
  hplmn:
    mcc: "999"
    mnc: "70"
  msin: "0000000120"

  # In 5G, the UE's identity to the AMF as a SUCI (Subscription Concealed Identifier)
  #
  # SUCI format is suci-<supi_type>-<MCC>-<MNC>-<routing_indicator>-<protection_scheme>-<public_key_id>-<scheme_output>
  # With default configuration, SUCI sent to AMF will be suci-0-999-70-0000-0-0-0000000120
  #
  # SUCI Routing Indicator allows the AMF to route the UE to the correct UDM
  routingindicator: "0000"
  #
  # SUCI Protection Scheme: 0 for Null-scheme, 1 for Profile A and 2 for Profile B
  protectionScheme: 0
  #
  # Home Network Public Key
  # Ignored with default Null-Scheme configuration
  homeNetworkPublicKey: "5a8d38864820197c3394b92613b20b91633cbd897119273bf8e4a6f4eec0a650"
  #
  # Home Network Public Key ID
  # Ignored ith default Null-Scheme configuration
  homeNetworkPublicKeyID: 1

  # IP version of the PDU sessions: IPv4 (default), IPv6 or IPv4v6.
  pdusessiontype: IPv4

  # Inner IPv4 tunnel MTU. 0 uses the N3 interface MTU minus 44 bytes.
  # Set a smaller value, e.g. 1400, to match the UPF or a lower path MTU.
  tunnelmtu: 0

  # UE's SIM credentials
  key: "00112233445566778899AABBCCDDEEFF"
  opc: "00112233445566778899AABBCCDDEEFF"
  amf: "8000"
  sqn: "00000000"

  # UE will request to establish a data session in this DNN (APN)
  dnn: "internet"
  # in the following slice
  snssai:
    sst: "01"
    sd: "000001" # optional, can be removed if not used

  # The UE's security capabilities that will be advertised to the AMF
  integrity:
    nia0: false
    nia1: false
    nia2: true
    nia3: false
  ciphering:
    # For debugging Wireshark traces, NEA0 is recommended, as the NAS messages 
    # will be sent in cleartext, and be decipherable in Wireshark.
    nea0: true
    nea1: false
    nea2: true
    nea3: false

# List of AMF that PacketRusher will try to connect to
amfif:
  - ip: "127.0.0.1"
    port: 38412
logs:
  level: 4
```

_This wiki page is based upon https://github.com/my5G/my5G-RANTester/wiki/Configuration_