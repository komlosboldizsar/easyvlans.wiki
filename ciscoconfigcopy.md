You can found the MIB [here](https://github.com/cisco/cisco-mibs/blob/main/v2/CISCO-CONFIG-COPY-MIB.my).

For compatibility please refeer to cisco's cisco-mib repo. Here is the [ReadMe](https://github.com/cisco/cisco-mibs/blob/main/README.md).

For use, add `<ciscocopyconfig />` tag inside the swtich snmp connection. The tag has no arguments.
```xml
<switch>
    <snmpv2>
        <ciscocopyconfig />
    </snmpv2>
</switch>
```