## GET /api/1/meta

Returns the meta data of the ezBEQ server

### RETURN:  
    version - hash of the catalogue version  
    load - time of the catalogue load from UNIX epoch  
    count - number of items in the catalogue  

### EXAMPLE:
```json
    {"version": "e4abd9b187d6b8897d637a50446a005ed89932fd\n", "loaded": 1619386417, "count": 3719}
```