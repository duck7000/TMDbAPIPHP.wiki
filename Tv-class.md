### Description of the working
You can use this class to get data from a specific tv serie on TMDb API<br>

### Calling the class

`$tmdb = new \Tmdb\Tv("66788");`

### Calling fetchTvData()
`$results = $tmdb->fetchTvData();`

### Results

@return array<br>
     array()
>           [id]                                        int         TMDb id
>           [imdbId]                                    string      IMDb id
>           [wikidataId]                                string      wikidata id
>           [tvdbId]                                    string      tvdb id
>           [name]                                      string      name
>           [originalName]                              string      original name
>           [overview]                                  string      plotoutline
>           [originalLanguage]                          string      original language
>           [firstAirDate]                              string      first release date
>           [lastAirDate]                               string      first release date 
>           [totalSeasons]                              int         total number of seasons
>           [totalEpisodes]                             int         total number of episodes
>           [tagline]                                   string      tagline
>           [originCountry] =>                          Array()     original countries
>               [0] => United States                    string      country name instead of iso code
>           [createdBy] =>                              Array()     tv series created by 
>               [0] => Array()
>                   [id] => 1636709                     int         creator person Id
>                   [name] => Brian Yorkey              string      creator person name
>           [spokenLanguages] =>                        Array()     spoken languages
>               [0] => Array()
>                   [iso639] => en
>                   [name] => English
>                   [englishName] => English
>           [genres] =>                                 Array()     genres 
>               [0] => Array()
>                   [id] => 27                          int         genre Id
>                   [name] => Horror                    string      genre Name
>           [type] => Scripted                          string      like scripted
>           [status] => Ended                           string      like released or in_production
>           [adult] => true                             bool        adult content
>           [inProduction] =>                           boolean     true if is in production
>           [homepage] =>                               string      homepage url
>           [popularity] => 4.5258                      float       popularity rank
>           [voteCount] => 4698                         int         total vote count
>           [voteAverage] => 6.695                      float       average vote rating
>           [contentRatings] =>                         Array()     content ratings of tv show
>               [0] => Array()
>                   [iso3166] => DE                     string      iso 3166 country code
>                   [countryName] => Germany            string      country name
>                   [rating] => 16                      string      rating value
>                   [descriptors] =>                    Array       descriptions about this rating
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
>                   [countryName] => Germany            string      country name
>                   [title] =>                          string      alternative title name
>                   [type] =>                           string      alternative title type (misspellings)
>           [images] =>                                 Array()     images
>               [backdrops] =>                          Array       Includes all images
>                   [0] => Array()
>                       [imgPath] => US                 string      image url
>                       [height] =>                     int         image height
>                       [width] =>                      int         image width
>                       [aspectRatio] =>                float       image aspect ratio
>           [videos] =>                                 Array()     video urls like trailer or teaser
>               [Trailer] => Array()
>                   [0] => Array()
>                       [tmdbVideoId] =>                int         TMDb video Id
>                       [name] => 1408                  string      video name
>                       [key] => lmB3FUVQ_28            string      video id (like youtube id)
>                       [site] => YouTube               string      video source website
>                       [size] => 1080                  int         video size like 720 or 1080
>                       [official] =>                   boolean     official video/trailer true or false
>           [keywords] =>                               Array()     keywords
>               [0] => Array()
>                   [id] => 612                         int         keyword Id
>                   [name] => Hotel                     string      keyword Name
>           [recommendations] =>                        Array()     Recommended titles
>               [0] => Array()
>                   [id] => 16996                       int         TMDb id
>                   [title] => 17 Again                 string      title name
>                   [originalTitle] => 17 Again         string      original name
>                   [firstAirDate] => 2009-03-11        string      first air date
>                   [voteAverage] => 6.313              float       average vote count
>                   [imgPath] =>                        string      poster image url
>           [cast] =>                                   Array()     cast members
>               [0] => Array()
>                   [id] => 3036                        int         TMDb person id
>                   [name] => John Cusack               string      cast name
>                   [originalName] => John Cusack       string      cast original name
>                   [imgPath] =>                        string      cast image url
>                   [roles] =>                          Array()
>                       [0] =>                          Array()
>                           [character] =>              string      Character name
>                           [creditId] =>               string      character credit id
>                           [episodeCount] =>           int         Character episode count
>           [crew] =>                                   Array()     crew like directing, writing
>               [directing] =>                          Array()     indexed by department camelCase
>                   [0] => Array()
>                       [id] => 29605                   int         TMDb person id
>                       [name] => Mikael Håfström       string      crew member name
>                       [originalName] =>               string      crew member original name
>                       [imgPath] =>                    string      crew member profile img url
>                       [jobs] =>                       Array()     crew member jobs
>                           [0] => Array
>                               [job] => Stunts         string      crew member job
>                               [creditId] =>           string      crew member creditId
>                               [episodeCount] => 1     int         crew member episode count
>           [networks] => Array()
>               [0] => Array()
>                   [id] => 213                         int         network Id
>                   [name] => Netflix                   string      network name
>                   [imgLogoPath] =>                    string      network logo img url
>           [seasons] => Array()
>               [1] =>                                  Array()     starts at 1, reflects real se number
>                   [id] => 77814                       int         season Id
>                   [name] => Season 1                  string      season name
>                   [overview] =>                       string      season overview
>                   [airdate] => 2017-03-31             string      season air date
>                   [seasonNumber] => 1                 int         season number
>                   [episodeCount] => 13                int         episode count for this season
>                   [voteAverage] => 7.8                float       season average votes
>                   [posterImgPath] =>                  string      season poster img url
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
>           [watchProviders] =>                         Array()     all watchproviders per country
>               [AE] => Array()     iso 3166 country code
>                   [link] =>                           string      TMDb url with watchproviders
>                       [buy] => Array()
>                           [0] => Array()
>                               [providerId] => 3       int         watch provider id
>                               [providerName] =>       string      watch provider name like Google
>                               [imgLogoPath] =>        string      watch provider logo img url
>           [reviews] =>                                Array()     Reviews written by users
>               [0] => Array()
>                   [id] => 58c21af2c3a36842de002d50    string      Review id?
>                   [author] => John Chard              string      review author
>                   [content] => Dolphin Sandwich.      string      review content