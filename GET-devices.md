## GET /api/1/meta

Returns the current device settings

### RETURN:  
    masterVolume - the value of master volume  
    mute - the master mute's status  
    slots - array of values for each configuration slot 
        possible slot values:  
            active - bool if the slot is the active slot
            canActivate - bool if the slot can be activated
            gain1 - the gain value of input 1  
            gain2 - the gain value of input 2  
            id - the configuration slot number
            last - the name of the last BEQ loaded to the slot
            mute1 - the mute status of input 1  
            mute2 - the mute status of input 2  


### EXAMPLE:
```json
{
  "masterVolume": "-0.0", 
  "mute": false, 
  "slots": [
    {
      "active": true, 
      "canActivate": true, 
      "gain1": "-0.0", 
      "gain2": "-0.0", 
      "id": "1", 
      "last": "Empty", 
      "mute1": false, 
      "mute2": false
    }, 
    {
      "active": false, 
      "canActivate": true, 
      "gain1": "-0.0", 
      "gain2": "-0.0", 
      "id": "2", 
      "last": "Empty", 
      "mute1": false, 
      "mute2": false
    }, 
    {
      "active": false, 
      "canActivate": true, 
      "gain1": "-0.0", 
      "gain2": "-0.0", 
      "id": "3", 
      "last": "Empty", 
      "mute1": false, 
      "mute2": false
    }, 
    {
      "active": false, 
      "canActivate": true, 
      "gain1": "-0.0", 
      "gain2": "-0.0", 
      "id": "4", 
      "last": "Empty", 
      "mute1": false, 
      "mute2": false
    }
  ]
}
```