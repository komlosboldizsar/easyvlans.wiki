# Interface controlling
The program has 3 type of controlling MIB
- Membership set
- Persist changes
- combined

Here is the avaiable MIBs
||Used Mib|Set Membership|Persist changes|
|:---|:----|:----:|:---:|
|[[ciscoconfigcopy]]|CISCO-CONFIG-COPY-MIB|❌|✅|
|[[ciscosbcopy]]|CISCOSB-COPY-MIB|❌|✅|
|[[ciscovlanmembership]]|CISCO-VLAN-MEMBERSHIP-MIB|✅|❌|
|[[dlinkdgs1210]]|(described in the module's page)|✅|✅|
|[[hpbasicconfig]]|HP-SWITCH-BASIC-CONFIG-MIB|❌|✅|
|[[oldciscosys]]|OLD-CISCO-SYS-MIB|❌|✅|
|[[qbridge]]|Q-BRIDGE-MIB|✅|❌|
|[[tplink]]|TPLINK-DOT1Q-VLAN-MIB<br>TPLINK-SYSTOOL-MIB|✅|✅|

# Interface status

The program use the mib-2 (RFC 1213) MIB to get [[Interface Status]]