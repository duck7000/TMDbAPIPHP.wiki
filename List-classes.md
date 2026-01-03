### Description of the working
You can use those classes to get popular, upcoming, etc. on TMDb API<br>
@Note: results are cached (if useCache is enabled in config)<br>
@Note: All methods don't use any parameters<br>
@Note: All methods have the same output array (see results for exceptions)

### Calling the classes

`$tmdb = new \Imdb\MovieList();`<br>
`$tmdb = new \Imdb\TvList();`<br>
`$tmdb = new \Imdb\PersonList();`<br><br>

### Calling MovieList methods
`$results = $tmdb->popularMovie();`<br>
`$results = $tmdb->upcomingMovie();`<br>
`$results = $tmdb->TopRatedMovie();`<br>
`$results = $tmdb->nowPlayingMovie();`<br><br>

### Calling TvList methods
`$results = $tmdb->popularTv();`<br>
`$results = $tmdb->topRatedTv();`<br>
`$results = $tmdb->onTheAirTv();`<br>
`$results = $tmdb->airingTodayTv();`<br><br>

### Calling PersonList methods
`$results = $tmdb->popular();`<br><br>

### Results

@return array[]<br>
     array()
>           [id]                                        int         TMDb id
>           [name/title]                                string      name/title
>           [originalName/originalTitle]                string      original name/title
>           [releaseDate/firstAirDate]                  string      release date/ first air date
>           [popularity]                                float       rank
>           [voteCount]                                 int         Omitted in Person class 
>           [voteAverage]                               float       Omitted in Person class
>           [knownFor]                                  array       Omitted in Movie and Tv class
>           [posterImgUrl/profileImgUrl]                string      poster/profile img url