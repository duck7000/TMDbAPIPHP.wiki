### Description of the working
You can use this class to get trending movie, tv or person on TMDb API<br>

### Calling the class

`$tmdb = new \Tmdb\Trending();`

### Calling trending()
`$results = $tmdb->trending("movie", "week");`<br>
`$results = $tmdb->trending("all", "day");`

### trending($type, $timeWindow)

###parameters
* @param string $type input trending type: movie, tv, person, all (default: all)<br>
* @param string $timeWindow input time window: day, week (default: week)<br>

### Results
* @return array
>           [id]                                        int         TMDb id
>           [name]                                      string      name
>           [originalName]                              string      original name
>           [date]                                      string      release date/ air date
>           [type]                                      string      movie type like movie, tv or person
>           [imgUrl]                                    string      poster/profile img url