### Description of the working
You can use this class to get data from a specific person on TMDb API<br>

### Calling the class
* @note id is always int<br>
`$tmdb = new \Tmdb\Person(3036);`

### Calling fetchPersonData()
`$results = $tmdb->fetchPersonData();`

### Results

@return array
>           [id]                                        int         TMDb id
>           [imdbId]                                    string      IMDb id
>           [wikidataId]                                string      wikidata id
>           [name]                                      string      name
>           [adult] => true                             bool        adult person/content
>           [originalName]                              string      original name
>           [gender]                                    string      gender like male, female non-binair
>           [biography]                                 string      biography description
>           [birthday]                                  string      birth day
>           [deathday]                                  string      death day (null if still alive)
>           [homepage] =>                               string      homepage url
>           [popularity] => 4.5258                      float       popularity rank
>           [placeOfBirth] => Evanston                  string      place of birth
>           [knownForDepartment] => Acting              string      known for department
>           [profileImgPath] =>                         string      profile image path url
>           [alsoKnownAs] =>                            Array()     Other names for this person
>               [0] => John Cusak                       string      other name
>           [cast] =>                                   Array()     cast credits for this person
>               [0] => Array()
>                   [id] => 3036                        int         TMDb title id
>                   [title] =>                          string      cast credit title
>                   [originalTitle] =>                  string      cast credit original title
>                   [imgPosterPath] =>                  string      cast credit poster image url
>                   [character] => Mike Enslin          string      cast credit character
>                   [creditId] =>                       string      cast credit id
>                   [releaseDate] =>                    string      cast credit release date
>                   [mediaType] =>                      string      cast credit media type
>           [crew] =>                                   Array()     crew like directing, writing
>               [directing] =>                          Array()     indexed by department camelCase
>                   [0] => Array()
>                       [id] => 29605                   int         TMDb title id
>                       [title] =>                      string      crew credit title
>                       [originalTitle] =>              string      crew credit title original title
>                       [imgPath] =>                    string      crew credit title poster img url
>                       [creditId] =>                   string      crew credit title id
>                       [releaseDate] =>                string      crew credit title release date
>                       [job] => Director               string      crew credit job description