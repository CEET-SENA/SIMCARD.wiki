<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="http://www.openairinterface.org/">
         <img src="https://github.com/CEET-SENA/spectrumanalyzer/assets/172843591/c4225b60-514d-483d-aec1-66559bcf4329" alt="" border=3 height=50 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "5">Tutoriales instalacion de software para SIMCARDS</font></b>
    </td>
  </tr>
</table>

# Author
**Luis Felipe Ariza Vesga** (larizav@sena.edu.co)
# Descripción
Esta wiki presenta una parte del proyecto 4G/5G. En este tutorial encontraremos un tutorial para instalar el software de 2 proveedores de tarjetas para SIMCARDS. Los dos proveedores son OSMOCOM y OpenCells. Ambas soluciones utilizan codigo abierto, por tanto es importante revisar primero la licencia para saber en que casos el usuario final puede modificar el codigo.
# OSMOCOM
Esta primera opcion es utilizada dentro del Centro de Electricidad, Electronica y Telecomunicaciones (CEET) del SENA. Ubicado en la SEDE COMPLEJO SUR, Localidad Antonio Nariño, Av. Cra 30 # 17B-25 sur.


![image](https://github.com/user-attachments/assets/73d884fa-18ef-4aae-8986-69fda6e491f6)
![image](https://github.com/user-attachments/assets/c35922d6-dc5c-4bbc-bc6c-e96ee046a06f)
## pySim
pySim es una plataforma compuesta por un conjunto de programas desarrollado en python para comunicarse con tarjetas SIM/UICC/USIM/ISIM.
La pagina principal se encuentra en https://osmocom.org/projects/pysim/wiki y el repositorio en https://github.com/osmocom/pysim.

### Actualizar las listas de paquetes .deb
```shell
sudo apt update
```
### Instalacion de dependencias
```shell
sudo apt-get install pcscd pcsc-tools libccid libpcsclite-dev python3-pyscard python3-serial python3-pip git -y
```
### Revision de los puertos usb y de cuales dispositivos se encuentran conectados.

```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/pysim$ lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 003: ID 413c:2113 Dell Computer Corp. KB216 Wired Keyboard
Bus 001 Device 004: ID 413c:301a Dell Computer Corp. Dell MS116 Optical Mouse
Bus 001 Device 005: ID 0bda:5760 Realtek Semiconductor Corp. Integrated_Webcam_FHD
Bus 001 Device 006: ID 8087:0aaa Intel Corp. Bluetooth 9460/9560 Jefferson Peak (JfP)
Bus 001 Device 007: ID 04e6:5116 SCM Microsystems, Inc. SCR331-LC1 / SCR3310 SmartCard Reader
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
```
### Reseteo del puerto usb cuyo dispositivo SCM Microsystems, Inc. SCR331-LC1 / SCR3310 SmartCard Reader esta conectado. Hacer esto solo si el puerto usb no reconoce el quemador de SIM Cards.

```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/pysim$ sudo usbreset 04e6:5116
Resetting SCR33xx v2.0 USB SC Reader ... ok
```
### Escanear regularmente los puertos USB para identificar cada lector de SIM Cards.

```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/pysim$ pcsc_scan
PC/SC device scanner
V 1.7.1 (c) 2001-2022, Ludovic Rousseau <ludovic.rousseau@free.fr>
SCardEstablishContext: Service not available.
```
### Resetear el servicio pcscd si el este no esta disponible

```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/pysim$ sudo systemctl restart pcscd.service 
```
### Escanear regularmente los puertos USB para identificar cada lector de SIM Cards.
En este caso el dispositivo lector esta conectado por USB y ha sido detectado por el servicio pcscd.

```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/pysim$ pcsc_scan
PC/SC device scanner
V 1.7.1 (c) 2001-2022, Ludovic Rousseau <ludovic.rousseau@free.fr>
Using reader plug'n play mechanism
Scanning present readers...
0: SCM Microsystems Inc. SCR 3310 [CCID Interface] (53312102226966) 00 00
 
Fri Jul 19 15:33:57 2024
 Reader 0: SCM Microsystems Inc. SCR 3310 [CCID Interface] (53312102226966) 00 00
  Event number: 0
  Card state: Card inserted, 
  ATR: 3B 9F 96 80 1F 87 80 31 E0 73 FE 21 1B 67 4A 4C 75 30 34 05 4B A9

ATR: 3B 9F 96 80 1F 87 80 31 E0 73 FE 21 1B 67 4A 4C 75 30 34 05 4B A9
+ TS = 3B --> Direct Convention
+ T0 = 9F, Y(1): 1001, K: 15 (historical bytes)
  TA(1) = 96 --> Fi=512, Di=32, 16 cycles/ETU
    250000 bits/s at 4 MHz, fMax for Fi = 5 MHz => 312500 bits/s
  TD(1) = 80 --> Y(i+1) = 1000, Protocol T = 0 
-----
  TD(2) = 1F --> Y(i+1) = 0001, Protocol T = 15 - Global interface bytes following 
-----
  TA(3) = 87 --> Clock stop: state H - Class accepted by the card: (3G) A 5V B 3V C 1.8V 
+ Historical bytes: 80 31 E0 73 FE 21 1B 67 4A 4C 75 30 34 05 4B
  Category indicator byte: 80 (compact TLV data object)
    Tag: 3, len: 1 (card service data byte)
      Card service data byte: E0
        - Application selection: by full DF name
        - Application selection: by partial DF name
        - BER-TLV data objects available in EF.DIR
        - EF.DIR and EF.ATR access services: by GET RECORD(s) command
        - Card with MF
    Tag: 7, len: 3 (card capabilities)
      Selection methods: FE
        - DF selection by full DF name
        - DF selection by partial DF name
        - DF selection by path
        - DF selection by file identifier
        - Implicit DF selection
        - Short EF identifier supported
        - Record number supported
      Data coding byte: 21
        - Behaviour of write functions: proprietary
        - Value 'FF' for the first byte of BER-TLV tag fields: invalid
        - Data unit in quartets: 2
      Command chaining, length fields and logical channels: 1B
        - Logical channel number assignment: by the interface device and card
        - Maximum number of logical channels: 4
    Tag: 6, len: 7 (pre-issuing data)
      Data: 4A 4C 75 30 34 05 4B
+ TCK = A9 (correct checksum)

Possibly identified card (using /usr/share/pcsc/smartcard_list.txt):
3B 9F 96 80 1F 87 80 31 E0 73 FE 21 1B 67 4A 4C 75 30 34 05 4B A9
	sysmoISIM-SJA2 (Telecommunication)
	https://osmocom.org/projects/cellular-infrastructure/wiki/SysmoISIM-SJA2
```
### Descargar del repositorio pysim desde git://git.osmocom.org/pysim
Es muy importante a la hora de instalar con python las dependencias, estas utilizen la opcion --break-system-packages, de lo contrario no sera posible hacer funcionar el lector de SIM Cards.

```shell
sudo apt-get install python3-pyscard python3-serial python3-pip
pip install pytlv --break-system-packages
git clone git://git.osmocom.org/pysim
cd pysim
pip3 install -r requirements.txt --break-system-packages
```

### Ejecutar el programa pySim-read que lee la informacion almacenada en la SIM Card.

```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/pysim$ ./pySim-read.py -p0
Using reader PCSC[SCM Microsystems Inc. SCR 3310 [CCID Interface] (53312102226966) 00 00]
Reading ...
Autodetected card type: sysmoISIM-SJA2
ICCID: 8988211000000543523
IMSI: 001010000010002
GID1: ffffffffffffffffffff
GID2: ffffffffffffffffffff
SMSP: ffffffffffffffffffffffffffffffffffffffffffffffffe1ffffffffffffffffffffffff0581005155f5ffffffffffff000000
SPN: Open5GS
Show in HPLMN: True
Hide in OPLMN: True
PLMNsel: 00f110ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff
PLMNwAcT:
	00f110ffff # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, EC-GSM-IoT, GSM, GSM COMPACT, NG-RAN, UTRAN, cdma2000 1xRTT, cdma2000 HRPD</center>
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused

OPLMNwAcT:
	00f110ffff # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, EC-GSM-IoT, GSM, GSM COMPACT, NG-RAN, UTRAN, cdma2000 1xRTT, cdma2000 HRPD
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused

HPLMNAcT:
	00f110ffff # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, EC-GSM-IoT, GSM, GSM COMPACT, NG-RAN, UTRAN, cdma2000 1xRTT, cdma2000 HRPD
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused

ACC: 0004
MSISDN (NPI=1 ToN=3): 10002
Administrative data: 00000002
	MS operation mode: normal
	Ciphering Indicator: disabled
SIM Service Table: ff33ffff3f003f0f300cf0c3f00000
	Service 1 - CHV1 disable function
	Service 2 - Abbreviated Dialling Numbers (ADN)
	Service 3 - Fixed Dialling Numbers (FDN)
	Service 4 - Short Message Storage (SMS)
	Service 5 - Advice of Charge (AoC)
	Service 6 - Capability Configuration Parameters (CCP)
	Service 7 - PLMN selector
	Service 8 - RFU
	Service 9 - MSISDN
	Service 10 - Extension1
	Service 13 - Last Number Dialled (LND)
	Service 14 - Cell Broadcast Message Identifier
	Service 17 - Service Provider Name
	Service 18 - Service Dialling Numbers (SDN)
	Service 19 - Extension3
	Service 20 - RFU
	Service 21 - VGCS Group Identifier List (EFVGCS and EFVGCSS)
	Service 22 - VBS Group Identifier List (EFVBS and EFVBSS)
	Service 23 - enhanced Multi-Level Precedence and Pre-emption Service
	Service 24 - Automatic Answer for eMLPP
	Service 25 - Data download via SMS-CB
	Service 26 - Data download via SMS-PP
	Service 27 - Menu selection
	Service 28 - Call control
	Service 29 - Proactive SIM
	Service 30 - Cell Broadcast Message Identifier Ranges
	Service 31 - Barred Dialling Numbers (BDN)
	Service 32 - Extension4
	Service 33 - De-personalization Control Keys
	Service 34 - Co-operative Network List
	Service 35 - Short Message Status Reports
	Service 36 - Network's indication of alerting in the MS
	Service 37 - Mobile Originated Short Message control by SIM
	Service 38 - GPRS
	Service 49 - MExE
	Service 50 - Reserved and shall be ignored
	Service 51 - PLMN Network Name
	Service 52 - Operator PLMN List
	Service 53 - Mailbox Dialling Numbers
	Service 54 - Message Waiting Indication Status
	Service 57 - Multimedia Messaging Service (MMS)
	Service 58 - Extension 8
	Service 59 - MMS User Connectivity Parameters

Traceback (most recent call last):
  File "/home/lfarizav/pysim/pySim/commands.py", line 335, in read_binary
    data, sw = self.send_apdu_checksw(pdu)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/commands.py", line 143, in send_apdu_checksw
    return self._tp.send_apdu_checksw(pdu, sw)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/transport/__init__.py", line 224, in send_apdu_checksw
    raise SwMatchError(rv[1], sw.lower(), self.sw_interpreter)
pySim.exceptions.SwMatchError: SW match failed! Expected 9000 and got 6984.

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/home/lfarizav/pysim/./pySim-read.py", line 250, in <module>
    (res, sw) = usim_card.read_ehplmn()
                ^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/legacy/cards.py", line 248, in read_ehplmn
    (res, sw) = self._scc.read_binary(EF_USIM_ADF_map['EHPLMN'])
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/commands.py", line 337, in read_binary
    raise ValueError('%s, failed to read (offset %d)' %
ValueError: SW match failed! Expected 9000 and got 6984., failed to read (offset 0)
```
### Otro ejemplo usando SIM Card de OpenCells
```shell
lfarizav@lfarizav-MacBookPro11-1:~/pysim$ ./pySim-read.py -p0
QSocketNotifier: Can only be used with threads started with QThread
Using reader PCSC[SCM Microsystems Inc. SCR 3310 [CCID Interface] (53312102226966) 00 00]
Reading ...
Autodetected card type: OpenCells-SIM
ICCID: 8988211000000543515
IMSI: 001010000010001
GID1: ffffffff
GID2: ffffffff
SMSP: ffffffffffffffffffffffffff1fffffffffffffffffffffffff1019ffffffffffffffffffffffff
SPN: Open5GS
Show in HPLMN: True
Hide in OPLMN: False
PLMNsel: 00f110ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff
PLMNwAcT:
	00f1107c00 # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, NG-RAN
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused

OPLMNwAcT:
	00f1107c00 # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, NG-RAN
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused
	ffffffffff # unused

HPLMNAcT:
	00f1107c00 # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, NG-RAN
	ffffffffff # unused
	ffffffffff # unused

ACC: 0001
MSISDN (NPI=1 ToN=0): 10001
Administrative data: 81000002
	MS operation mode: type_approval_and_specific_facilities
	Ciphering Indicator: disabled
SIM Service Table: ff33ffff00003f033000f0c3
	Service 1 - CHV1 disable function
	Service 2 - Abbreviated Dialling Numbers (ADN)
	Service 3 - Fixed Dialling Numbers (FDN)
	Service 4 - Short Message Storage (SMS)
	Service 5 - Advice of Charge (AoC)
	Service 6 - Capability Configuration Parameters (CCP)
	Service 7 - PLMN selector
	Service 8 - RFU
	Service 9 - MSISDN
	Service 10 - Extension1
	Service 13 - Last Number Dialled (LND)
	Service 14 - Cell Broadcast Message Identifier
	Service 17 - Service Provider Name
	Service 18 - Service Dialling Numbers (SDN)
	Service 19 - Extension3
	Service 20 - RFU
	Service 21 - VGCS Group Identifier List (EFVGCS and EFVGCSS)
	Service 22 - VBS Group Identifier List (EFVBS and EFVBSS)
	Service 23 - enhanced Multi-Level Precedence and Pre-emption Service
	Service 24 - Automatic Answer for eMLPP
	Service 25 - Data download via SMS-CB
	Service 26 - Data download via SMS-PP
	Service 27 - Menu selection
	Service 28 - Call control
	Service 29 - Proactive SIM
	Service 30 - Cell Broadcast Message Identifier Ranges
	Service 31 - Barred Dialling Numbers (BDN)
	Service 32 - Extension4
	Service 49 - MExE
	Service 50 - Reserved and shall be ignored
	Service 51 - PLMN Network Name
	Service 52 - Operator PLMN List
	Service 53 - Mailbox Dialling Numbers
	Service 54 - Message Waiting Indication Status
	Service 57 - Multimedia Messaging Service (MMS)
	Service 58 - Extension 8

Done !
```shell

### Quemar una SIM Card 
Para quemar la SIM Card es importante seguir estos pasos:
### Descargar el Java Runtime Environment
```shell
sudo apt install default-jre
```
### Clonar el repositorio

```shell
lfarizav@lfarizav-MacBookPro11-1:~$ git clone https://github.com/herlesupreeth/CoIMS_Wiki
Cloning into 'CoIMS_Wiki'...
remote: Enumerating objects: 66, done.
remote: Counting objects: 100% (66/66), done.
remote: Compressing objects: 100% (43/43), done.
remote: Total 66 (delta 37), reused 48 (delta 23), pack-reused 0
Receiving objects: 100% (66/66), 12.81 MiB | 8.33 MiB/s, done.
Resolving deltas: 100% (37/37), done.
lfarizav@lfarizav-MacBookPro11-1:~$ cd CoIMS_Wiki/
lfarizav@lfarizav-MacBookPro11-1:~/CoIMS_Wiki$ alias gp="java -jar $PWD/gp.jar"
lfarizav@lfarizav-MacBookPro11-1:~/CoIMS_Wiki$ 
```
### Abonados
Se toma la informacion de los abonados utilizados por el investigador y dinamizador SENNOVA CEET, Mauricio Vargas en su pagina de Github: https://github.com/MAlexVR/docker_open5gs
```shell
VALUE	SIM 1
IMSI	001010000010001
MSISDN	10001
MCC	001
MNC	01
ADM1	87025588
ICCID	8988211000000543515
Ki	5BAD8598D1F631E3ED76F9333B8AA26F
OPc	BA5205DDC6FCA1DF6B83A1CC69859514
ICCID	8988211000000543515
IMS DOMAIN	ims.mnc001.mcc001.3gppnetwork.org
IMPI	001010000010001@ims.mnc001.mcc001.3gppnetwork.org	
IMPU	sip:001010000010001@ims.mnc001.mcc001.3gppnetwork.org tel:10001 sip:10001@ims.mnc001.mcc001.3gppnetwork.org	
PCSCF	pcscf.ims.mnc001.mcc001.3gppnetwork.org
KIC1	CD9DB47453E5691B48971F86DFB408CE
KID1	35132A622B39BFCCA25B84FE61C088BF
KIK1	3381C956F30710A607061D5414F5F040

VALUE	SIM 2
IMSI	001010000010002
MSISDN	10002
MCC	001
MNC	01
ADM1	45314232
ICCID	8988211000000543523
Ki	DA4EDB6503743D404DA2F91A4446C26F
OPc	1CFA68FDE88DCA322C1BF33D0F2709A0
ICCID	8988211000000543523
IMS DOMAIN	ims.mnc001.mcc001.3gppnetwork.org
IMPI    001010000010002@ims.mnc001.mcc001.3gppnetwork.org
IMPU	sip:001010000010002@ims.mnc001.mcc001.3gppnetwork.org tel:10002 sip:10002@ims.mnc001.mcc001.3gppnetwork.org
PCSCF	pcscf.ims.mnc001.mcc001.3gppnetwork.org
KIC1	056C8B738C1BCECA4F3A9C722E65562B
KID1	3F1D9A5FCEBB175644FDFDCBDE6B0E7C
KIK1	4054195F4984B8DA0ABF5B62393F0435
```

### Programar SIM Card
```shell
lfarizav@lfarizav-MacBookPro11-1:~/pysim$ python3 pySim-prog.py --pcsc-device=0 --type="sysmoISIM-SJA2" --name=Open5GS --pin-adm=85049428 --acc=0003 --iccid=8988211000000543524 --imsi=001010000010003 --mcc=001 --mnc=01 --ki=5BAD8598D1F631E3ED76F9333B8AA26F --opc=BA5205DDC6FCA1DF6B83A1CC69859514 --msisdn=10003 --ims-hdomain=ims.mnc001.mcc001.3gppnetwork.org --impi=001010000010003@ims.mnc001.mcc001.3gppnetwork.org --impu=sip:001010000010003@ims.mnc001.mcc001.3gppnetwork.org --pcscf=pcscf.ims.mnc001.mcc001.3gppnetwork.org
QSocketNotifier: Can only be used with threads started with QThread
Using reader PCSC[SCM Microsystems Inc. SCR 3310 [CCID Interface] (53312102226966) 00 00]
Ready for Programming: Insert card now (or CTRL-C to cancel)
Generated card parameters :
 > Name     : Open5GS
 > SMSP     : e1ffffffffffffffffffffffff0581005155f5ffffffffffff000000
 > ICCID    : 8988211000000543524
 > MCC/MNC  : 001/01
 > IMSI     : 001010000010003
 > Ki       : 5BAD8598D1F631E3ED76F9333B8AA26F
 > OPC      : BA5205DDC6FCA1DF6B83A1CC69859514
 > ACC      : 0003
 > ADM1(hex): 3835303439343238
 > OPMODE   : None
Programming ...
Warning: Programming of the ICCID is not implemented for this type of card.

Card programming failed with an exception:
---------------------8<---------------------
Traceback (most recent call last):
  File "/home/lfarizav/pysim/pySim/commands.py", line 335, in read_binary
    data, sw = self.send_apdu_checksw(pdu)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/commands.py", line 143, in send_apdu_checksw
    return self._tp.send_apdu_checksw(pdu, sw)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/transport/__init__.py", line 224, in send_apdu_checksw
    raise SwMatchError(rv[1], sw.lower(), self.sw_interpreter)
pySim.exceptions.SwMatchError: SW match failed! Expected 9000 and got 6984.

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/home/lfarizav/pysim/pySim-prog.py", line 797, in <module>
    rc = process_card(scc, opts, first, ch)
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim-prog.py", line 749, in process_card
    card.program(cp)
  File "/home/lfarizav/pysim/pySim/legacy/cards.py", line 1498, in program
    sw = self.update_ehplmn(p['mcc'], p['mnc'])
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/legacy/cards.py", line 255, in update_ehplmn
    data = self._scc.read_binary(
           ^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/commands.py", line 337, in read_binary
    raise ValueError('%s, failed to read (offset %d)' %
ValueError: SW match failed! Expected 9000 and got 6984., failed to read (offset 0)
---------------------8<---------------------

Programming failed: Remove card from reader

lfarizav@lfarizav-MacBookPro11-1:~/pysim$ ./pySim-read.py -p0
QSocketNotifier: Can only be used with threads started with QThread
Using reader PCSC[SCM Microsystems Inc. SCR 3310 [CCID Interface] (53312102226966) 00 00]
Reading ...
Autodetected card type: sysmoISIM-SJA2
ICCID: 8988211000000543507
IMSI: 001010000010003
GID1: ffffffffffffffffffff
GID2: ffffffffffffffffffff
SMSP: ffffffffffffffffffffffffffffffffffffffffffffffffe1ffffffffffffffffffffffff0581005155f5ffffffffffff000000
SPN: Open5GS
Show in HPLMN: True
Hide in OPLMN: True
PLMNsel: 00f110ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff
PLMNwAcT:
	00f110ffff # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, EC-GSM-IoT, GSM, GSM COMPACT, NG-RAN, UTRAN, cdma2000 1xRTT, cdma2000 HRPD
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused

OPLMNwAcT:
	00f110ffff # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, EC-GSM-IoT, GSM, GSM COMPACT, NG-RAN, UTRAN, cdma2000 1xRTT, cdma2000 HRPD
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused

HPLMNAcT:
	00f110ffff # MCC: 001 MNC: 01 AcT: E-UTRAN NB-S1, E-UTRAN WB-S1, EC-GSM-IoT, GSM, GSM COMPACT, NG-RAN, UTRAN, cdma2000 1xRTT, cdma2000 HRPD
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused
	ffffff0000 # unused

ACC: 0003
MSISDN (NPI=1 ToN=3): 10003
Administrative data: 00000002
	MS operation mode: normal
	Ciphering Indicator: disabled
SIM Service Table: ff33ffff3f003f0f300cf0c3f00000
	Service 1 - CHV1 disable function
	Service 2 - Abbreviated Dialling Numbers (ADN)
	Service 3 - Fixed Dialling Numbers (FDN)
	Service 4 - Short Message Storage (SMS)
	Service 5 - Advice of Charge (AoC)
	Service 6 - Capability Configuration Parameters (CCP)
	Service 7 - PLMN selector
	Service 8 - RFU
	Service 9 - MSISDN
	Service 10 - Extension1
	Service 13 - Last Number Dialled (LND)
	Service 14 - Cell Broadcast Message Identifier
	Service 17 - Service Provider Name
	Service 18 - Service Dialling Numbers (SDN)
	Service 19 - Extension3
	Service 20 - RFU
	Service 21 - VGCS Group Identifier List (EFVGCS and EFVGCSS)
	Service 22 - VBS Group Identifier List (EFVBS and EFVBSS)
	Service 23 - enhanced Multi-Level Precedence and Pre-emption Service
	Service 24 - Automatic Answer for eMLPP
	Service 25 - Data download via SMS-CB
	Service 26 - Data download via SMS-PP
	Service 27 - Menu selection
	Service 28 - Call control
	Service 29 - Proactive SIM
	Service 30 - Cell Broadcast Message Identifier Ranges
	Service 31 - Barred Dialling Numbers (BDN)
	Service 32 - Extension4
	Service 33 - De-personalization Control Keys
	Service 34 - Co-operative Network List
	Service 35 - Short Message Status Reports
	Service 36 - Network's indication of alerting in the MS
	Service 37 - Mobile Originated Short Message control by SIM
	Service 38 - GPRS
	Service 49 - MExE
	Service 50 - Reserved and shall be ignored
	Service 51 - PLMN Network Name
	Service 52 - Operator PLMN List
	Service 53 - Mailbox Dialling Numbers
	Service 54 - Message Waiting Indication Status
	Service 57 - Multimedia Messaging Service (MMS)
	Service 58 - Extension 8
	Service 59 - MMS User Connectivity Parameters

Traceback (most recent call last):
  File "/home/lfarizav/pysim/pySim/commands.py", line 335, in read_binary
    data, sw = self.send_apdu_checksw(pdu)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/commands.py", line 143, in send_apdu_checksw
    return self._tp.send_apdu_checksw(pdu, sw)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/transport/__init__.py", line 224, in send_apdu_checksw
    raise SwMatchError(rv[1], sw.lower(), self.sw_interpreter)
pySim.exceptions.SwMatchError: SW match failed! Expected 9000 and got 6984.

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/home/lfarizav/pysim/./pySim-read.py", line 250, in <module>
    (res, sw) = usim_card.read_ehplmn()
                ^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/legacy/cards.py", line 248, in read_ehplmn
    (res, sw) = self._scc.read_binary(EF_USIM_ADF_map['EHPLMN'])
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/lfarizav/pysim/pySim/commands.py", line 337, in read_binary
    raise ValueError('%s, failed to read (offset %d)' %
ValueError: SW match failed! Expected 9000 and got 6984., failed to read (offset 0)
lfarizav@lfarizav-MacBookPro11-1:~/pysim$ 


```
Para esta tarea es importante tener a la mano 

```shell

```


## OpenCells
Laurent Thomas contruyo y maneja el proyecto de la compania Open Cells. La pagina principal se encuentra en https://open-cells.com.
Esta opcion es utilizada por el investigador Luis Felipe Ariza Vesga y es traida desde Francia, donde realizo su pasantia internacional en  EURECOM como parte de su doctorado en telecomunicaciones.

![image](https://github.com/user-attachments/assets/607b657c-467d-4391-922a-f05ea3001b9c)![image](https://github.com/user-attachments/assets/470eeb9e-2d9c-4987-9c0e-79002a400d72)

### Ir a la pagina https://open-cells.com/index.php/uiccsim-programing/ y descargar el repositorio.

```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~$ wget https://open-cells.com/d5138782a8739209ec5760865b1e53b0/uicc-v3.3.tgz
--2024-07-23 13:35:00--  https://open-cells.com/d5138782a8739209ec5760865b1e53b0/uicc-v3.3.tgz
Resolving open-cells.com (open-cells.com)... 91.234.194.210
Connecting to open-cells.com (open-cells.com)|91.234.194.210|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 650972 (636K) [application/x-gzip]
Saving to: ‘uicc-v3.3.tgz’

uicc-v3.3.tgz       100%[===================>] 635.71K   593KB/s    in 1.1s    

2024-07-23 13:35:03 (593 KB/s) - ‘uicc-v3.3.tgz’ saved [650972/650972]
```
### Descomprimir el archivo uicc-v3.3.tgz
```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~$ tar -xvzf uicc-v3.3.tgz 
uicc-v3.3/
uicc-v3.3/program_uicc
uicc-v3.3/aes.h
uicc-v3.3/program_uicc_pcsc
uicc-v3.3/Makefile
uicc-v3.3/uicc.h
uicc-v3.3/milenage.h
uicc-v3.3/REAME.txt
uicc-v3.3/program_uicc.c
```

### Ingresar a la carpeta uicc-v3.3
```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~$ cd uicc-v3.3/
```
## Eliminar el archivo 
```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/uicc-v3.3$ ls
aes.h     milenage.h    program_uicc.c     REAME.txt
Makefile  program_uicc  program_uicc_pcsc  uicc.h
lfarizav@lfarizav-OptiPlex-5260-AIO:~/uicc-v3.3$ rm program_uicc
lfarizav@lfarizav-OptiPlex-5260-AIO:~/uicc-v3.3$ ls
aes.h     milenage.h      program_uicc_pcsc  uicc.h
Makefile  program_uicc.c  REAME.txt
lfarizav@lfarizav-OptiPlex-5260-AIO:~/uicc-v3.3$ 
```
### Realizar make
```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/uicc-v3.3$ make
g++ --std=c++11 -g3 -I. -Wall program_uicc.c -o program_uicc
lfarizav@lfarizav-OptiPlex-5260-AIO:~/uicc-v3.3$ ls
aes.h     milenage.h    program_uicc.c     REAME.txt
Makefile  program_uicc  program_uicc_pcsc  uicc.h
```
### Leer una SIM Card
```shell
lfarizav@lfarizav-OptiPlex-5260-AIO:~/uicc-v3.3$ sudo ./program_uicc

Existing values in USIM
ICCID: 89860061100000000001
WARNING: iccid luhn encoding of last digit not done 
USIM IMSI: 208930100001101
PLMN selector: : 0x02f8397c
Operator Control PLMN selector: : 0x02f8397c
Home PLMN selector: : 0x02f8397c
USIM MSISDN: 00000001
USIM Service Provider Name: OpenAirInterface

No ADM code of 8 figures, can't program the UICC
```
### Quemar la SIM Card
Es importante saber que para utilizar una SIM Card y programarla es necesario comprar una SIM Card abierta. OpenCells vende sus propias SIM Cards y por lo general trae la informacion que se muestra previamente. Es MUY IMPORTANTE mencionar que para quemar las SIM Card de OpenCells es necesario utilizar un codigo ADM compuesto por 5 digitos que es proporcionado por el OpenCells.
Un ejemplo para quemar una SIM Card usando la solucion de OpenCells es el siguiente:
```shell
lfarizav@lfarizav-MacBookPro11-1:~/Downloads$ sudo ./program_ucicc --adm 12345678 --opc 1CFA68FDE88DCA322C1BF33D0F2709A0 --key DA4EDB6503743D404DA2F91A4446C26F --spn Open5GS --imsi 001010000010002 --iccid 8988211000000543523 --isdn 10002 --authenticate

Existing values in USIM
ICCID: 8988211000000543515f
WARNING: iccid luhn encoding of last digit not done 
USIM IMSI: 001010000010001
PLMN selector: : 0x00f1107c
Operator Control PLMN selector: : 0x00f1107c
Home PLMN selector: : 0x00f1107c
USIM MSISDN: 10001f
USIM Service Provider Name: Open5GS

Setting new values

Reading UICC values after uploading new values
ICCID: 8988211000000543523f
WARNING: iccid luhn encoding of last digit not done 
USIM IMSI: 001010000010002
PLMN selector: : 0x00f1107c
Operator Control PLMN selector: : 0x00f1107c
Home PLMN selector: : 0x00f1107c
USIM MSISDN: 10002f
USIM Service Provider Name: Open5GS
Succeeded to authentify with SQN: 46710
set HSS SQN value as: 46742
```
### otro ejemplo es 
```shell
lfarizav@lfarizav-MacBookPro11-1:~/Downloads/uicc-v3.3$ sudo ./program_uicc --adm 12345678 --opc BA5205DDC6FCA1DF6B83A1CC69859514 --key 5BAD8598D1F631E3ED76F9333B8AA26F --spn Open5GS --imsi 001010000010001 --iccid 8988211000000543515 --isdn 10001 --authenticate

Existing values in USIM
ICCID: 8988211000000543523f
WARNING: iccid luhn encoding of last digit not done 
USIM IMSI: 001010000010002
PLMN selector: : 0x00f1107c
Operator Control PLMN selector: : 0x00f1107c
Home PLMN selector: : 0x00f1107c
USIM MSISDN: 10002f
USIM Service Provider Name: Open5GS

Setting new values

Reading UICC values after uploading new values
ICCID: 8988211000000543515f
WARNING: iccid luhn encoding of last digit not done 
USIM IMSI: 001010000010001
PLMN selector: : 0x00f1107c
Operator Control PLMN selector: : 0x00f1107c
Home PLMN selector: : 0x00f1107c
USIM MSISDN: 10001f
USIM Service Provider Name: Open5GS
Succeeded to authentify with SQN: 46742
set HSS SQN value as: 46774
```
