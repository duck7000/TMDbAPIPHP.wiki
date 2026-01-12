### Description of the working
fetch watch providers for Tv and Movies if you provide id and $type<br>
It is a standalone class and is not used in other classes

### Calling the class

`$tmdb = new \Imdb\WatchProviders();`<br><br>

### Calling method:
`$results = $tmdb->fetchWatchProviders($id, $type);`<br><br>

### Search parameters

* $id   int|string input tv or movie id<br>
* $type  string input media type, "tv" or "movie" is supported<br>

### Results

@return array<br>
     array()
>           [watchProviders] =>                         Array       all watchproviders per country
>               [AE] =>                                 Array       iso 3166 country code
>                   [link] =>                           string      TMDb url with watchproviders
>                       [buy] => Array()
>                           [0] => Array()
>                               [providerId] => 3       int         watch provider id
>                               [providerName] =>       string      watch provider name like Google
>                               [imgLogoPath] =>        string      watch provider logo img url