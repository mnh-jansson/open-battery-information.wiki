# Makita LXT

The protocol Makita use is based on Maxims 1-Wire protocol, the reset procedure (start of communication), skip ROM and read ROM functions are implemented. The timing differs from the standard.

## MC908JK3E based BMS boards (NOT SUPPORTED)
> [!CAUTION]
> MC908JK3E based BMS boards do not have any cell monitoring or protection mechanism implemented and should not be used even if unlocked

### LIP5002
Microcontroller: MC908JK3E

Charge fuse: 1808 15A

:x: **NOT SUPPORTED**

![LIP5002-FRONT](https://github.com/user-attachments/assets/ecf577d3-70dd-40c6-b53a-62fbc0d58945)
![LIP5002-BACK](https://github.com/user-attachments/assets/f39eac24-2037-49ac-9958-c8f0332444a4)


### LIPW001
Microcontroller: MC908JK3E

Charge fuse: SFH 1215 15A (15AH3)

:x: **NOT SUPPORTED**

![LIPW001-FRONT](https://github.com/user-attachments/assets/7bf72856-b22b-4d52-b328-f127ac5b8167)
![LIPW001-BACK](https://github.com/user-attachments/assets/ec8538e4-6bd1-43d5-81ea-8fde89a20dec)



## uPD78F0513 based BMS boards (NOT SUPPORTED)

### LIPW002
Microcontroller: uPD78F0513

Charge fuse: 15AH3 15A

:x: **NOT SUPPORTED**

![LIPW002-FRONT](https://github.com/user-attachments/assets/3de09ac5-4ac1-493a-ab86-2b863bcaef9f)
![LIPW002-BACK](https://github.com/user-attachments/assets/b00f555f-3502-46d4-ac35-c2bb4f5b3eaf)


### LIPW003
Microcontroller: uPD78F0513

Charge fuse: 15AH3 15A

:x: **NOT SUPPORTED**

![LIPW003-FRONT](https://github.com/user-attachments/assets/9b306971-a591-41c3-be14-2d984540795d)
![LIPW003-FRONT](https://github.com/user-attachments/assets/bfa38c2b-7fdb-457b-a01b-5fba86d71a30)

### LIPW005
Microcontroller: uPD78F0513

Charge fuse: 15AH3 15A

:x: **NOT SUPPORTED**

![LIPW005-FRONT](https://github.com/user-attachments/assets/a90da237-b9bb-4562-906b-9b9b003f9a81)
![LIPW005-BACK](https://github.com/user-attachments/assets/ea294145-287b-448c-9781-1596a6be72da)


### LIPW006
Microcontroller: uPD78F0513

Charge fuse: 15AH3 15A

Main fuses: 2x JHC 7358 50A

:x: **NOT SUPPORTED**

![LIPW006-FRONT](https://github.com/user-attachments/assets/68c34474-4086-4f79-b4aa-c4832f3587dc)
![LIPW006-BACK](https://github.com/user-attachments/assets/e21c13eb-bd0c-452c-9f45-b56ea7cd1e1f)


### LIPW011 (1-894-767-21)

Microcontroller: uPD78F0513

Main fuses: 3x SFK 30A

:x: **NOT SUPPORTED**

> [!NOTE]
> Certain boards have the part number "1-894-767-21" printed in place of "LIPW011"

![LIPW011-FRONT](https://github.com/user-attachments/assets/6f875d3a-6a85-4e88-8967-56377578d6f9)
![LIPW011-BACK](https://github.com/user-attachments/assets/87efaeab-4672-4006-8160-9526be7e0bbc)
![LIPW011A-BACK](https://github.com/user-attachments/assets/db69c2c0-754a-431d-a82a-1183551c3dbf)


### LIPW012
Microcontroller: uPD78F0513

Charge fuse: D6SC5 15A

:x: **NOT SUPPORTED**

![LIPW012-FRONT](https://github.com/user-attachments/assets/2418e302-81c8-4025-ad11-b34baebf9659)
![LIPW012-BACK](https://github.com/user-attachments/assets/b9e9b733-1468-448b-882c-ef1e8047f4d8)


### LIPW013
Microcontroller: uPD78F0513

Charge fuse: D6SC5 15A

:x: **NOT SUPPORTED**

![LIPW013-FRONT](https://github.com/user-attachments/assets/0c52146a-8de1-4af0-ab0d-cc129b567a14)
![LIPW013-BACK](https://github.com/user-attachments/assets/6ea4fd8a-6e0a-4aba-8794-fa931946f2ca)

### BL1820/Unmarked PCB Model
Microcontroller: uPD78F0513  

Found in BL1820 (*not* -B, no battery meter/LEDs)

Charge fuse: 15AH5 15A

:x: **NOT SUPPORTED**

![UNKNOWN-FRONT](https://github.com/user-attachments/assets/6b7a4328-1b8f-47d6-85d9-dd88f46119a7)
![UNKNOWN-BACK](https://github.com/user-attachments/assets/2abdb76e-3895-4054-98a1-04a66fec7c29)



## RL78/STM32 based BMS boards (SUPPORTED)

### LIPW014
Microcontroller: MAK02

Charge fuse: D6SC5 15A

:white_check_mark: **SUPPORTED**

![LIPW014-FRONT](https://github.com/user-attachments/assets/48d7116b-cf4a-4c31-b17d-b32046ab230c)
![LIPW014-BACK](https://github.com/user-attachments/assets/0850fcb8-477b-42b1-b4d1-d3bf775d6298)


### LIPW015
Microcontroller: MAK02

Charge fuse: D6SC5 15A

:white_check_mark: **SUPPORTED**

![LIPW015-FRONT](https://github.com/user-attachments/assets/b15d234a-d31e-40f1-861a-ade37806f525)
![LIPW015-BACK](https://github.com/user-attachments/assets/e175794b-7e7a-47aa-afb5-7396fdb55a73)


### LIPW017
Microcontroller: STM32L051C8

Main fuses: 3x SFK 30A

:white_check_mark: **SUPPORTED**

> [!IMPORTANT]
> To prevent the charger's red LED from flashing, you must disconnect the jumper labeled 29 (located at the top, near the fuse) before soldering the PCB back in place. Once the PCB has been soldered back in place, reconnect jumper 29.

> [!WARNING]
> If the battery locks after charging, there is currently no known fix and the board should be swapped. 

> [!WIN]
> Если после разблокировки аккумулятора он отказывается заряжаться на родной зарядке (мигает индикатор перегрева), надо "взбодрить"  предохранитель. Кратковременно замкнуть + и - аккумулятора. Не помогает, процедуру повторить.

![LIPW017-FRONT](https://github.com/user-attachments/assets/ea7b09e4-bd74-48f4-81c0-aa68fb354ba7)
![LIPW017-BACK](https://github.com/user-attachments/assets/cb7740ca-2cf5-4cba-9341-8c008740b6e1)


### BL1850B-D
Microcontroller: NEC/Renesas RAJ240080DFP (RL78)

Main fuses: 3x SFK 30A

:white_check_mark: **SUPPORTED**

![BL1850B-D-FRONT](https://github.com/user-attachments/assets/284b7faf-6ed6-4f1b-bc29-f8b7690aa0aa)
![BL1850B-D-BACK](https://github.com/user-attachments/assets/0b949117-f3c0-416a-9e3e-b206340d58c9)


### BL1850B
Microcontroller: NEC/Renesas RAJ240080DFP (RL78)

Main fuses: 3x SFK 30A

:white_check_mark: **SUPPORTED**

![BL1850B-FRONT](https://github.com/user-attachments/assets/0516dc41-7bfa-4db4-a02c-3a3d75fefa0f)
![BL1850B-BACK](https://github.com/user-attachments/assets/bc258cf8-7001-4e7a-b23d-401d376a55fa)


### BL1840B
Microcontroller: NEC/Renesas RAJ240080DFP (RL78)

Charge fuse: D6SC5 15A

:white_check_mark: **SUPPORTED**

![BL1840B-FRONT](https://github.com/user-attachments/assets/eec58dc4-420f-443c-a379-423b33852381)
![BL1840B-BACK](https://github.com/user-attachments/assets/ede9b8d1-4ac9-453b-85dd-040e56103b7d)

### BL1815N BL1820
Microcontroller: MAK01

Charge fuse: D6SC5 15A

:white_check_mark: **SUPPORTED**

![BL1815N-FRONT](https://github.com/user-attachments/assets/2cc5d9a8-56c9-4801-9bdb-1cf369c973db)
![BL1815N-FRONT2](https://github.com/user-attachments/assets/c8b1303b-1dc0-4a0d-9d41-e0112d062173)
![BL1815N-BACK](https://github.com/user-attachments/assets/5f026ca0-acc7-4dbe-8241-a1b8863f9d39)







