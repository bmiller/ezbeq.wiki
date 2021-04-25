## GET /api/1/search

Searches the catalogue and returns matching BEQ titles.

### Paramaters:
audiotypes - filters based on the audio types returned from [GET /audiotypes](https://github.com/bmiller/ezbeq/wiki/GET-audiotypes)  
    authors - filters based on the authors returned from [GET /authors](https://github.com/bmiller/ezbeq/wiki/GET-authors)    
    contenttypes - filters based on the content types returned from [GET /contenttypes](https://github.com/bmiller/ezbeq/wiki/GET-contenttypes)    
    years - filters based on the year returned from [GET /years](https://github.com/bmiller/ezbeq/wiki/GET-years)  
    fields - the BEQ metadata fields to return. All fields are returned if not supplied. 

### RETURN:  
    Array of BEQ objects.  Fields are dependent on the fields parameter key. 


### EXAMPLE:
```json
[
  {
    "id" : "a18d2f9866618f98028247e889cfde18a8595043\n_3713",
    "rating" : "NR",
    "author" : "mobe1969",
    "audioTypes" : [
      "DTS-HD MA 5.1"
    ],
    "contentType" : "TV",
    "episodes" : "5",
    "source" : "Disc",
    "title" : "Firefly",
    "overview" : "In the year 2517, after the arrival of humans in a new star system, follow the adventures of the renegade crew of Serenity, a \"Firefly-class\" spaceship. The ensemble cast portrays the nine characters who live on Serenity.",
    "season" : "1",
    "sortTitle" : "firefly",
    "language" : "English",
    "year" : 2002,
    "images" : [
      "https:\/\/gitlab.com\/Mobe1969\/beq-reports\/-\/raw\/master\/TV%20Series\/Firefly\/Firefly%20%282002%29%28S01-E05%29%20DTS-HD%20MA%205.1.jpg"
    ],
    "theMovieDB" : "1437",
    "genres" : [
      "Drama",
      "Action & Adventure",
      "Sci-Fi & Fantasy"
    ],
    "beqcUrl" : "https:\/\/beqcatalogue.readthedocs.io\/en\/latest\/mobe1969\/firefly\/#season-1-episode-5"
  },
  {
    "id" : "a18d2f9866618f98028247e889cfde18a8595043\n_3714",
    "rating" : "NR",
    "author" : "mobe1969",
    "audioTypes" : [
      "DTS-HD MA 5.1"
    ],
    "contentType" : "TV",
    "episodes" : "6",
    "source" : "Disc",
    "title" : "Firefly",
    "overview" : "In the year 2517, after the arrival of humans in a new star system, follow the adventures of the renegade crew of Serenity, a \"Firefly-class\" spaceship. The ensemble cast portrays the nine characters who live on Serenity.",
    "season" : "1",
    "sortTitle" : "firefly",
    "language" : "English",
    "year" : 2002,
    "images" : [
      "https:\/\/gitlab.com\/Mobe1969\/beq-reports\/-\/raw\/master\/TV%20Series\/Firefly\/Firefly%20%282002%29%28S01-E06%29%20DTS-HD%20MA%205.1.jpg"
    ],
    "theMovieDB" : "1437",
    "genres" : [
      "Drama",
      "Action & Adventure",
      "Sci-Fi & Fantasy"
    ],
    "beqcUrl" : "https:\/\/beqcatalogue.readthedocs.io\/en\/latest\/mobe1969\/firefly\/#season-1-episode-6"
  }
]
```