### Description of the working
You can use this class to get data from a specific person on TMDb API<br>

### Calling the class
* @note id is always int<br>
`$tmdb = new \Tmdb\Person(3036);`

### Calling fetchPersonData()
`$results = $tmdb->fetchPersonData();`

### Results
* @return array
>           [id]                                        int         TMDb id
>           [imdbId]                                    string      IMDb id
>           [wikidataId]                                string      wikidata id
>           [name]                                      string      name
>           [adult]                                     bool        adult person/content
>           [originalName]                              string      original name
>           [gender]                                    string      gender like male, female non-binair
>           [biography]                                 string      biography description
>           [birthday]                                  string      birth day
>           [deathday]                                  string      death day (null if still alive)
>           [homepage]                                  string      homepage url
>           [popularity]                                float       popularity rank
>           [placeOfBirth]                              string      place of birth
>           [knownForDepartment]                        string      known for department
>           [profileImgPath]                            string      profile image path url
>           [alsoKnownAs]                               array       Other names for this person
>               [0]                                     string      other name
>           [cast]                                      array       cast credits for this person
>               [0] array
>                   [id]                                int         TMDb title id
>                   [title]                             string      cast credit title
>                   [originalTitle]                     string      cast credit original title
>                   [imgPosterPath]                     string      cast credit poster image url
>                   [character]                         string      cast credit character
>                   [creditId]                          string      cast credit id
>                   [releaseDate]                       string      cast credit release date
>                   [mediaType]                         string      cast credit media type
>           [crew]                                      array       crew like directing, writing
>               [directing]                             array       indexed by department camelCase
>                   [0] array
>                       [id]                            int         TMDb title id
>                       [title]                         string      crew credit title
>                       [originalTitle]                 string      crew credit title original title
>                       [imgPath]                       string      crew credit title poster img url
>                       [creditId]                      string      crew credit title id
>                       [releaseDate]                   string      crew credit title release date
>                       [job]                           string      crew credit job description