# Configuration File Markdown

## Specify XML Version (Optional)
In the first line, you can specify the XML version, like: `<?xml version="1.0" encoding="utf-8"?>`.

You must follow standard XML rules, as the parser does not correct incorrect syntax.

## Configuration

### Root Tag
The configuration must be enclosed within the `<easyvlans>` and `</easyvlans>` tags.

### One Instance
You may allow only one running instance of the program using the `<one_instance>` tag. This tag should be placed inside the root tag. You can specify the instance using the `id` attribute and set the program to hide on startup with the `start_visible` attribute.

Example:
```xml
<one_instance id="network1" start_visible="true"/>
```

## Remote
The program has built-in interfaces to control switches from one place. You can specify these interfaces between the `<remotes>` and `</remotes>` tags.
### SNMP
Currently, the only available remote is the **SNMP Agent**. You can enable it using the `<snmp />` tag.

#### Tag Attributes:
- `port`
- `community_read`
- `community_write`

Example:
```xml
<remotes>
    <snmp port="161" community_read="public" community_write="private"/>
</remotes>
```

### EmberPlus

You can enable it using the `<emberplus />` tag.

#### Tag Attributes:
- `port` optional, Default: 9000
- `auto_persist` optional, Default: true
- `identity` optional, Default: `EasyVLANs`

If you disable auto-persist, you can still save changes by setting the persist boolean to true.

The source signal in the 1:n matrix is the VLANs, with the signal ID corresponding to the VLAN ID. The destination signal ID is determined based on the remote index property.

For more information about the protocol, visit the [Ember+ GitHub repository](https://github.com/Lawo/ember-plus). To view the Ember tree, use the EmberPlus Viewer (also available in the EmberPlus repository).

Example:
```xml
<remotes>
    <emberplus auto_persist="false" />
</remotes>
```

## VLANs
You can specify the available VLANs between the `<vlans>` and `</vlans>` tags.

### VLAN
To do this, add `<vlan>` tags. The tags have two attributes: `id` and `name`.

### VLAN Set
You can create a group of VLANs, called a VLAN set. To do this, create a `<vlanset>` tag inside the `<vlans>` section. The `<vlanset>` tag has `id` and `vlans` attributes. In the `vlans` attribute, you can list VLANs, separated by a comma (`,`).

We will describe VLAN set usage below in this documentation.

Example:
```xml
<vlans>
    <vlan id="17" name="Events"/>
    <vlan id="85" name="System"/>
    <vlan id="9" name="MGMNT"/>
    <vlanset id="color" vlans="85,9"/>
</vlans>
```

## Switches
You can add switches between the `<switches>` and `</switches>` tags. Each switch must be described using the `<switch>` tag. This tag has two attributes: `id` and `name`. The `id` is used for configuration references, and the `name` is displayed in the GUI.

### Connection
Inside the switch configuration, you must specify the SNMP version and connection details. Both SNMPv1 and SNMPv2 are supported. Use the `<snmpv1>` or `<snmpv2>` tag with the following attributes:

#### Attributes:
- `ip`: IP address of the switch
- `port`: SNMP port of the switch
- `community_string`: Community string with read-write permission
- `trap_port` (optional): Port on the computer to receive traps from switches (each switch must have a unique port)
- `trap_community_string`
- `trap_version_strict`: Boolean - If true, the SNMP version used for traps must match the connection version.

### MIBs
Inside the SNMP configuration, you need to specify the device MIBs. Usage and further information are available on the [[MIBs]] page. You can add multiple MIBs (e.g., one for setting VLANs and another for enabling persistent changes).

### Polling
You can add poll switches using the <poll /> tag.

The tag has three properties:

 - `method`: Specifies which method to poll.
 - `interval` (in seconds): Defines the polling interval.
 - `offset` (in seconds): Prevents overload by delaying the start of polling. The poll first waits for the offset, then begins periodic polling at the specified interval.

The available polling methods are:
 - `read_interface_status`: Queries port status if the switch supports MIB methods for interface status.
 - `read_switch_boottime`: Queries boot time status if the switch supports MIB methods for boot time status.
 - `read_vlan_membership`: Queries VLAN membership.

Example:
```xml
<switch>
    <poll method="read_interface_status" interval="10" offset="5">
    <poll method="read_vlan_membership" interval="10" offset="0">
</switch>
```

## Ports
After defining switches, you can add the `<ports>` tag to describe the ports managed by the program.

### Page
Inside the `<ports>` section, you can add a `<page>` tag. The `<page>` tag has only one attribute, `title`, which is displayed in the GUI. You can create subpages by nesting `<page>` tags inside one another.

### Port
You can define ports anywhere between the `<ports>` and `</ports>` tags. The GUI organizes ports as described in the configuration.

#### Port Attributes:
- `label`: Port name in GUI
- `switch`: Refers to the switch by its `id`
- `index`: Port index
- `remote-index`: If using remotes, specifies an index to reference this port
- `vlans`: By default, all configured VLANs are listed as options for all ports. To restrict available VLANs, use the `vlans` attribute and list VLAN numbers separated by commas (`,`). Alternatively, reference a VLAN set using `#` followed by the VLAN set ID.

Example:
```xml
<ports>
    <page title="Audition Hall">
        <port label="UPLINK" switch="mghsw" index="1"/>
        <port label="STUDIO" switch="mghsw" index="2" vlans="#color"/>
        <port label="LB:3" switch="mghsw" index="3"/>
        <page title="Patch Panel">
            <port label="Crestron" switch="mghsw" index="24" remote-index="3"/>
        </page>
    </page>
</ports>
```

This corrected version improves grammar, spelling, and clarity while maintaining the original meaning and intent.

