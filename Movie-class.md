### Description of the working
You can use this class to get data from a specific movie on TMDb API<br>

### Calling the class
* @note id is always int<br>
`$tmdb = new \Tmdb\Movie(3021);`

### Calling fetchMovieData()
`$results = $tmdb->fetchMovieData();`

### Results

@return array
>           [id]                                        int         TMDb id
>           [imdbId]                                    string      IMDb id
>           [wikidataId]                                string      wikidata id
>           [title]                                     string      title
>           [originalTitle]                             string      originalTitle
>           [overview]                                  string      plotoutline
>           [originalLanguage]                          string      original language
>           [releaseDate]                               string      release date
>           [releaseDates] =>                           Array       release dates (incl certifications)
>               [0] => Array()
>                   [iso3166] => AR                     string      iso 3166_1 country code
>                   [countryName] => Germany            string      country name
>                   [releaseDates] =>                   Array       release dates info
>                       [0] => Array()
>                           [certification] => 13       string      certification
>                           [note] =>                   string      notes
>                           [type] => Theatrical        string      release type like theatrical
>                           [releaseDate] =>            string      release date (2007-01-14)
>                           [descriptors] =>            Array       descriptors? (always empty, no idea)
>                           [iso639] =>                 string      iso 639_1 language code
>           [runtime]                                   int         runtime in min
>           [tagline]                                   string      tagline
>           [originCountry] =>                          Array       original countries
>               [0] => United States                    string      country name
>           [spokenLanguages] =>                        Array       spoken languages
>               [0] => Array()
>                   [iso639] => en
>                   [name] => English
>                   [englishName] => English
>           [genres] =>                                 Array       genres 
>               [0] => Array()
>                   [id] => 27                          int         genre Id
>                   [name] => Horror                    string      genre Name
>           [status] => Released                        string      like released or in_production
>           [adult] => true                             bool        adult content
>           [revenue] => 133000000                      int         total amount of income
>           [budget] => 25000000                        int         total amount of budget
>           [homepage] =>                               string      homepage url
>           [popularity] => 4.5258                      float       popularity rank
>           [voteCount] => 4698                         int         total vote count
>           [voteAverage] => 6.695                      float       average vote rating
>           [posterImgPath] =>                          string      poster image path url
>           [productionCompanies] =>                    Array       production companies
>               [0] => Array()
>                   [id] => 7405                        int         company Id
>                   [name] => Dimension                 string      company name
>                   [originCountry] => US               string      company origin country
>                   [logoImgPath] =>                    string      company logo image path url
>           [productionCountries] =>                    Array       production countries
>               [0] => Array()
>                   [iso3166] => US                     string      iso 3166 country notation
>                   [name] => USA                       string      full country name
>           [alternativeTitles] =>                      Array       alternative title names
>               [0] => Array()
>                   [iso3166] => US                     string      iso 3166 country notation
>                   [countryName] => Germany            string      country name
>                   [title] =>                          string      alternative title name
>                   [type] =>                           string      alternative title type (misspellings)
>           [images] =>                                 Array       images
>               [backdrops] =>                          Array       Includes all images
>                   [0] => Array()
>                       [imgPath] => US                 string      image url
>                       [height] =>                     int         image height
>                       [width] =>                      int         image width
>                       [aspectRatio] =>                float       image aspect ratio
>           [videos] =>                                 Array       video urls like trailer or featurette
>               [Trailer] => Array()
>                   [0] => Array()
>                       [tmdbVideoId] =>                int         TMDb video Id
>                       [name] => 1408                  string      video name
>                       [key] => lmB3FUVQ_28            string      video id (like youtube id)
>                       [site] => YouTube               string      video source website
>                       [size] => 1080                  int         video size like 720 or 1080
>                       [official] =>                   boolean     official video/trailer true or false
>           [keywords] =>                               Array       keywords
>               [0] => Array()
>                   [id] => 612                         int         keyword Id
>                   [name] => Hotel                     string      keyword Name
>           [recommendations] =>                        Array       Recommended titles
>               [0] => Array()
>                   [id] => 16996                       int         TMDb id
>                   [title] => 17 Again                 string      title name
>                   [originalTitle] => 17 Again         string      original name
>                   [releaseDate] => 2009-03-11         string      release date
>                   [voteAverage] => 6.313              float       average vote count
>                   [imgPath] =>                        string      poster image url
>           [cast] =>                                   Array       cast members
>               [0] => Array()
>                   [id] => 3036                        int         TMDb person id
>                   [name] => John Cusack               string      cast name
>                   [originalName] => John Cusack       string      cast original name
>                   [imgPath] =>                        string      cast image url
>                   [character] => Mike Enslin          string      cast character
>                   [castId] => 19                      int         cast id
>                   [creditId] =>                       string      cast credit id
>                   [order] =>                          int         cast order of appearance/importance?
>           [crew] =>                                   Array       crew like directing, writing
>               [directing] =>                          Array()     indexed by department camelCase
>                   [0] => Array()
>                       [id] => 29605                   int         TMDb person id
>                       [name] => Mikael Håfström       string      crew member name
>                       [originalName] =>               string      crew member original name
>                       [imgPath] =>                    string      crew member profile img url
>                       [creditId] =>                   string      crew member credit id
>                       [job] => Director               string      crew member job description
>           [watchProviders] =>                         Array       all watchproviders per country
>               [AE] =>                                 Array       iso 3166 country code
>                   [link] =>                           string      TMDb url with watchproviders
>                       [buy] => Array()
>                           [0] => Array()
>                               [providerId] => 3       int         watch provider id
>                               [providerName] =>       string      watch provider name like Google
>                               [imgLogoPath] =>        string      watch provider logo img url
>           [reviews] =>                                Array       Reviews written by users
>               [0] => Array()
>                   [id] => 58c21af2c3a36842de002d50    string      Review id?
>                   [author] => John Chard              string      review author
>                   [content] => Dolphin Sandwich.      string      review content