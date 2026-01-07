### Description of the working
**This class is meant as a internal class to fetch seasons and episodes**<br>
It is possible to use it on its own if you provide id and totalSeasons<br>

### Calling the class

`$tmdb = new \Imdb\Seasons();`<br><br>

### Calling method:
`$results = $tmdb->fetchSeasonsEpisodes($id, $totalSeasons);`<br><br>

### Results

@return array[]<br>
     array()
>           [id]                           int         TMDb id
>           [adult]                        boolean     adult title, true