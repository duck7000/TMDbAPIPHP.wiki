### Description of the working
**This class is meant as an internal class to fetch watch providers for Tv and Movie class**<br>
It is possible to use it on its own if you provide id and $type<br>

### Calling the class

`$tmdb = new \Imdb\WatchProviders();`<br><br>

### Calling method:
`$results = $tmdb->fetchWatchProviders($id, $type);`<br><br>

### Results

@return array<br>
     array()
>           [watchProviders] =>                         Array()     all watchproviders per country
>               [AE] => Array()     iso 3166 country code
>                   [link] =>                           string      TMDb url with watchproviders
>                       [buy] => Array()
>                           [0] => Array()
>                               [providerId] => 3       int         watch provider id
>                               [providerName] =>       string      watch provider name like Google
>                               [imgLogoPath] =>        string      watch provider logo img url