### Description of the working
**This class is meant as a internal class to fetch watch providers for Tv and Movie class**<br>
It is possible to use it on its own if you provide id and $type<br>

### Calling the class

`$tmdb = new \Imdb\WatchProviders();`<br><br>

### Calling method:
`$results = $tmdb->fetchWatchProviders($id, $type);`<br><br>

### Results

@return array<br>
     array()
>           [seasonsEpisodes] =>                        Array()     seasons and episodes
>               [1] =>                                  Array()     starts at 1, reflects real se number
>                   [1] =>                              Array()     starts at 1, reflects real ep number
>                       [id] => 1199962                 int         episode id
>                       [name] => Tape 1, Side A        string      episode name
>                       [airdate] => 2017-03-31         string      episode air date
>                       [overview] =>                   string      episode overview/plotoutline
>                       [runtime] => 54                 int         episode runtime in min
>                       [seasonNumber] => 1             int         season number (equal to array index)
>                       [episodeNumber] => 1            int         episode number (equal to array index)
>                       [imgStillPath] =>               string      episode still image url