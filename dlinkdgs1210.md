You can found the MIB [here](https://ftp.dlink.ru/pub/Switch/DGS-1210%20Series/SNMP/).

For compatibility please refeer to dlinks webpage.

D-link has changed the OID basesd on the switch version.
The program has the following version compatibility

- DGS-1210 24AX 
- DGS-1210 28CX 
- DGS-1210 48AX 
- DGS-1210 52BX

The program will work with all revision of the following modell.

For use, add `<dlinkdgs1210>` tag inside the swtich snmp connection. The tag has no arguments.
To set modell add the tag insede.
```xml
<switch>
    <snmpv2>
        <dlinkdgs1210>
            <model>28cx</model>
        </dlinkdgs1210>
    </snmpv2>
</switch>
```