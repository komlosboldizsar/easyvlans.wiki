You can found the MIB [here](https://mibs.observium.org/mib/HP-SWITCH-BASIC-CONFIG-MIB/).


For use, add `<hpbasicconfig />` tag inside the swtich snmp connection. The tag has no arguments.
```xml
<switch>
    <snmpv2>
        <hpbasicconfig />
    </snmpv2>
</switch>
```