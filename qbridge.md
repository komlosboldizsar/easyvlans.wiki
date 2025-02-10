You can found the MIB [here](https://github.com/cisco/cisco-mibs/blob/main/v2/Q-BRIDGE.my).

For compatibility please refeer to cisco's cisco-mib repo. Here is the [ReadMe](https://github.com/cisco/cisco-mibs/blob/main/README.md).

For use, add `<qbridge />` tag inside the swtich snmp connection. The tag has the following childtag
 - `<set_membership_variant>`
    - cbs (default, if you not add variant tag, this will be selected)
    - sg220 (in this modul there is no need to unset the previuse untagged port)
- `<nopvid />` The program will not set the incoming pvid (In basic usage, no need to use this)
- `<port_index_offset>` In some case the ports numbering not beginig with 0 or 1 in the SNMP. You can use offset to increment all ports number once.

Example:
```xml
<switch>
    <snmpv2>
        <qbridge>
            <set_membership_variant>cbs</set_membership_variant>
            <nopvid />
            <port_index_offset>48</port_index_offset>
        </qbridge>
    </snmpv2>
</switch>
```