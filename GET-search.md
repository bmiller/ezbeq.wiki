## GET /api/1/search

Searches the catalogue and returns matching BEQ titles.

### Paramaters:
    audiotypes - filters based on the audio types returned from [GET /audiotypes](https://github.com/bmiller/ezbeq/wiki/GET-audiotypes)  
    authors - filters based on the authors returned from [GET /authors](https://github.com/bmiller/ezbeq/wiki/GET-authors)    
    contenttypes - filters based on the content types returned from [GET /contenttypes](https://github.com/bmiller/ezbeq/wiki/GET-contenttypes)    
    years - filters based on the year returned from [GET /years](https://github.com/bmiller/ezbeq/wiki/GET-years)
    fields - the BEQ metadata fields to return. All fields are returned if not supplied. 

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

```