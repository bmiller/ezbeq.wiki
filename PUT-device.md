## PUT /api/1/device/<slot id>

Configures the device for the given slot.  The parameters is a JSON packet that contains a command and associated values. 0 is used for the slot id to perform a master setting.

### COMMANDS:
<details>
  <summary>activate - Activates the slot</summary>
 
```json
EXAMPLE:
{"command": "activate"}
```
</details>

<details>
  <summary>gain - sets the gain for the channel on the slot</summary>
 
```json
PARAMS:
    channel - The input channel to adjust the gain on.  Channel 0 will adjust the gain for both channels.
    value - the value to set the gain to. [-127, 0] for master, [-72, 12] for input channels.
EXAMPLE:
    {"channel":"1","value":"-0.5","command":"gain"}
```
</details>

<details>
  <summary>load - loads a BEQ to the slot. Command key is optional.</summary>
 
```json
PARAMS:
    id - The id number of the BEQ from the catalogue.
EXAMPLE:
    {"command":"load", "id":"a18d2f9866618f98028247e889cfde18a8595043\n_3713"}
```
</details>

<details>
  <summary>mute - sets the mute for the channel on the slot</summary>
 
```json
PARAMS:
    channel - The input channel to adjust the mute on.  Channel 0 will adjust the gain for both channels.
    value - the value to set the mute state to.  "on" to mute, "off" too unmute.
EXAMPLE:
    {"channel":"1","value":"on","command":"mute"}
```
</details>

### RETURN:  
   Returns the device state from the [GET devices](https://github.com/bmiller/ezbeq/wiki/GET-devices) call