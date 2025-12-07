### Description of the working
You can use this class to get data from a specific movie on TMDb API<br>

### Calling the class

`$tmdb = new \Imdb\Movie("3021");`

### Calling fetchMovieData()
`$results = $tmdb->fetchMovieData();`

### Results

@return array<br>
     array()
>           ['id']                                       string      TMDb id
>           ['imdbId']                                   string      IMDb id
>           ['title']                                    string      title
>           ['originalTitle']                            string      originalTitle
>           ['overview']                                 string      plotoutline
>           ['originalLanguage']                         string      original language
>           ['releaseDate']                              string      release date 
>           ['runtime']                                  int         runtime in min
>           ['tagline']                                  string      tagline
>           [originCountry] =>                           Array()     original countries
>               [0] => US
>           [spokenLanguages] =>                         Array()     spoken languages
>               [0] => Array()
>                   [iso639] => en
>                   [name] => English
>                   [englishName] => English
>           [genre] =>                                  Array()     genres 
>               [0] => Array()
>                   [id] => 27                          int         genre Id
>                   [name] => Horror                    string      genre Name
>           [status] => Released                        string      like released or in_production
>           [revenue] => 133000000                      int         total amount of income
>           [budget] => 25000000                        int         total amount of budget
>           [homepage] =>                               string      homepage url
>           [popularity] => 4.5258                      float       popularity rank
>           [voteCount] => 4698                         int         total vote count
>           [voteAverage] => 6.695                      float       average vote rating
>           [posterImgPath] =>                          string      poster image path url
>           [productionCompanies] =>                    Array()     production companies
>               [0] => Array()
>                   [id] => 7405                        int         company Id
>                   [name] => Dimension                 string      company name
>                   [originCountry] => US               string      company origin country
>                   [logoImgPath] =>                    string      company logo image path url
>           [productionCountries] =>                    Array()     production countries
>               [0] => Array()
>                   [iso3166] => US                     string      iso 3166 country notation
>                   [name] => USA                       string      full country name
>           [alternativeTitles] =>                      Array()     alternative title names
>               [0] => Array()
>                   [iso3166] => US                     string      iso 3166 country notation
>                   [title] =>                          string      alternative title name
>                   [type] =>                           string      alternative title type like misspellings
>           [images] =>                                 Array()     backdrop images
>               [0] => Array()
>                   [imgPath] => US                     string      backdrop image url
>                   [height] =>                         int         image height
>                   [width] =>                          int         image width
>                   [aspectRatio] =>                    float       string      image aspect ratio
>                   [videos] =>                         Array()     video urls like trailer or featurette
>                       [Trailer] => Array()
>                           [0] => Array()
>                               [tmdbVideoId] =>        string      TMDb video Id
>                               [name] => 1408          string      video name
>                               [key] => lmB3FUVQ_28    string      video id (like youtube id)
>                               [site] => YouTube       string      video source website
>                               [size] => 1080          int         video size like 720 or 1080
>                               [official] =>           boolean     official video/trailer true or false