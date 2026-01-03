### Description of the working
You can use this class to get trending movie, tv or person on TMDb API<br>
@Note: results are cached (if useCache is enabled in config)

### Calling the class

`$tmdb = new \Imdb\Trending();`

### Calling trending()
`$results = $tmdb->trending("movie", "week");`<br>
`$results = $tmdb->trending("all", "day");`

### trending($type, $timeWindow) parameters

* $type (string): input trending type: movie, tv, person, all (default: all)<br>
* $timeWindow (string): input time window: day, week (default: week)<br>

### Results

@return array[]<br>
     array()
>           [id]                                        int         TMDb id
>           [name]                                      string      name
>           [originalName]                              string      original name
>           [date]                                      string      release date/ air date
>           [type]                                      string      movie type like movie, tv or person
>           [imgUrl]                                    string      poster/profile img url