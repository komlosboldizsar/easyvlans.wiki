The interface status and interface speed based on MIB-II RFC. You can find the RFC [here](https://www.ietf.org/rfc/rfc1213.txt)

To use add <if> tag inside the snmp connection.
The tag has the following arguments
- trap_filter
    - You can set a filter for the traps:
        - link_up
        - link_down

The tag has the following child tags:
- `<fix_poll_status_on_trap />` - Sometimes the program not get the port state after the progam start. To fix this, add this tag. This will Read the states, and not wait until the trap arrive.
- `<only_for_ports>` - this only get state of the port that is added to the GUI. Otherwise the program will walk the entire port table.
- `<port_index_offset>` - n some case the ports numbering not beginig with 0 or 1 in the SNMP. You can use offset to increment all ports number once.


Example:
```xml
<switch>
    <snmpv2>
        <if trap_filter="link_up,link_down"/>
            <fix_poll_status_on_trap />
            <only_for_ports />
            <port_index_offset>48</port_index_offset>
        </if>
    </snmpv2>
</switch>
```