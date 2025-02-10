You can found the MIB in the TP-Link webpage 
For compatibility please refeer to tplink webpage.

The modul use the following MIBs
- TPLINK-DOT1Q-VLAN-MIB
- TPLINK-SYSTOOL-MIB

For persistent save add `<tplinksystool />` tag.


To use dot1q modul, add  `<tplinkdot1qvlan>` tag.
For this module, you need to create port mapping for each port.
Example
```xml
<switch>
    <snmpv2>
        <tplinkdot1qvlan>
            <port_mappings>
                <port_mapping>
                    <local_index>1</local_index>
                    <snmp_index>1</snmp_index>
                    <simple_id>1</simple_id>
                    <three_part_id>1</three_part_id>
                    <count>1</count>
                </port_mapping>
            </port_mappings>
        </tplinkdot1qvlan>
    </snmpv2>
</switch>
```