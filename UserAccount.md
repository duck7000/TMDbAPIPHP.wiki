### Description of the working
You can use this class to get info on your user account methods on TMDb API<br>
favorite, rated, watchlist or details<br>
@Note: results are not cached<br>
@Note: All methods don't use any parameters<br>
@Note: All methods have the same output array (see output array for exceptions)

### Calling the class

`@param $id int|string your user account id (see wiki page to get it)`<br>
`$tmdb = new \Imdb\UserAccount($id);`<br><br>

### Calling UserAccount methods:
`$results = $tmdb->details();`        (details of your account)<br>
`$results = $tmdb->favoriteMovie();`  (favorite movie list)<br>
`$results = $tmdb->favoriteTv();`     (favorite tv show list)<br>
`$results = $tmdb->ratedMovie();`     (rated movies list)<br>
`$results = $tmdb->ratedTv();`        (rated tv show list)<br>
`$results = $tmdb->watchlistMovie();` (watchlist movies)<br>
`$results = $tmdb->watchlistTv();`    (watchlist tv shows)<br><br>

### Results
Difference in output for movie or tv

@return array[]<br>
     array()
>           [id]                                        int         TMDb id
>           [name/title]                                string      name/title
>           [username]                                  string      name/title                   (only for details()
>           [originalName/originalTitle]                string      original name/title          (omitted for details())
>           [releaseDate/firstAirDate]                  string      release date/ first air date (omitted for details())
>           [popularity]                                float       rank                         (omitted for details())
>           [voteCount]                                 int         vote count                   (omitted for details())
>           [voteAverage]                               float       vote average                 (omitted for details())
>           [posterImgUrl]                              string      poster img url               (omitted for details())