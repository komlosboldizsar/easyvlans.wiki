The MIB name is CISCOSB-COPY-MIB

For compatibility please refeer to cisco's cisco-mib repo. Here is the [ReadMe](https://github.com/cisco/cisco-mibs/blob/main/README.md).

For use, add `<ciscosbcopy />` tag inside the swtich snmp connection. The tag has no arguments.
```xml
<switch>
    <snmpv2>
        <ciscosbcopy />
    </snmpv2>
</switch>
```