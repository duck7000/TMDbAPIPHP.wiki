### Description of the working
Get a list of all movie, people or tv ids that have been changed in the past 24 hours<br>
The id's itself are NOT changed, only the data connected to it<br>
@Note: All methods don't use any parameters<br>
@Note: All methods have the same output array

### Calling the class

`$tmdb = new \Tmdb\Changes();`<br><br>

### Calling UserAccount methods:
`$results = $tmdb->fetchMovieChanges();`<br>
`$results = $tmdb->fetchTvChanges();`<br>
`$results = $tmdb->fetchPersonChanges();`<br><br>

### Results

@return array[]<br>
     array()
>           [id]                           int         TMDb id
>           [adult]                        boolean     adult title, true