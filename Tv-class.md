### Description of the working
You can use this class to get data from a specific tv serie on TMDb API<br>

### Calling the class

`$tmdb = new \Tmdb\Tv("66788");`

### Calling fetchTvData()
`$results = $tmdb->fetchTvData();`

### Results
* @return array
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
>           [originCountry]                             array       original countries
>               [0]                                     string      country name instead of iso code
>           [createdBy]                                 array       tv series created by 
>               [0] array
>                   [id]                                int         creator person Id
>                   [name]                              string      creator person name
>           [spokenLanguages]                           array       spoken languages
>               [0] array
>                   [iso639]                            string
>                   [name]                              string
>                   [englishName]                       string
>           [genres]                                    array       genres 
>               [0] array
>                   [id]                                int         genre Id
>                   [name]                              string      genre Name
>           [type]                                      string      like scripted
>           [status]                                    string      like released or in_production
>           [adult]                                     bool        adult content
>           [inProduction]                              bool        true if is in production
>           [homepage]                                  string      homepage url
>           [popularity]                                float       popularity rank
>           [voteCount]                                 int         total vote count
>           [voteAverage]                               float       average vote rating
>           [contentRatings]                            array       content ratings of tv show
>               [0] array
>                   [iso3166]                           string      iso 3166 country code
>                   [countryName]                       string      country name
>                   [rating]                            string      rating value
>                   [descriptors]                       array       descriptions about this rating
>           [posterImgPath]                             string      poster image path url
>           [productionCompanies]                       array       production companies
>               [0] array
>                   [id]                                int         company Id
>                   [name]                              string      company name
>                   [originCountry]                     string      company origin country
>                   [logoImgPath]                       string      company logo image path url
>           [productionCountries]                       array       production countries
>               [0] array
>                   [iso3166]                           string      iso 3166 country notation
>                   [name]                              string      full country name
>           [alternativeTitles]                         array       alternative title names
>               [0] array
>                   [iso3166]                           string      iso 3166 country notation
>                   [countryName]                       string      country name
>                   [title]                             string      alternative title name
>                   [type]                              string      alternative title type (misspellings)
>           [images]                                    array       images
>               [backdrops]                             array       Includes all images
>                   [0] array
>                       [imgPath]                       string      image url
>                       [height]                        int         image height
>                       [width]                         int         image width
>                       [aspectRatio]                   float       image aspect ratio
>           [videos]                                    array       video urls like trailer or teaser
>               [Trailer] array
>                   [0] array
>                       [tmdbVideoId]                   int         TMDb video Id
>                       [name]                          string      video name
>                       [key]                           string      video id (like youtube id)
>                       [site]                          string      video source website
>                       [size]                          int         video size like 720 or 1080
>                       [official]                      bool        official video/trailer true or false
>           [keywords]                                  array       keywords
>               [0] array
>                   [id]                                int         keyword Id
>                   [name]                              string      keyword Name
>           [recommendations]                           array       Recommended titles
>               [0] array
>                   [id]                                int         TMDb id
>                   [title]                             string      title name
>                   [originalTitle]                     string      original name
>                   [firstAirDate]                      string      first air date
>                   [voteAverage]                       float       average vote count
>                   [imgPath]                           string      poster image url
>           [cast]                                      array       cast members
>               [0] array
>                   [id]                                int         TMDb person id
>                   [name]                              string      cast name
>                   [originalName]                      string      cast original name
>                   [imgPath]                           string      cast image url
>                   [roles]                             array
>                       [0]                             array
>                           [character]                 string      Character name
>                           [creditId]                  string      character credit id
>                           [episodeCount]              int         Character episode count
>           [crew]                                      array       crew like directing, writing
>               [directing]                             array       indexed by department camelCase
>                   [0] array
>                       [id]                            int         TMDb person id
>                       [name]                          string      crew member name
>                       [originalName]                  string      crew member original name
>                       [imgPath]                       string      crew member profile img url
>                       [jobs]                          array       crew member jobs
>                           [0] array
>                               [job]                   string      crew member job
>                               [creditId]              string      crew member creditId
>                               [episodeCount]          int         crew member episode count
>           [networks] array
>               [0] array
>                   [id]                                int         network Id
>                   [name]                              string      network name
>                   [imgLogoPath]                       string      network logo img url
>           [seasons] array
>               [1]                                     array       starts at 1, reflects real se number
>                   [id]                                int         season Id
>                   [name]                              string      season name
>                   [overview]                          string      season overview
>                   [airdate]                           string      season air date
>                   [seasonNumber]                      int         season number
>                   [episodeCount]                      int         episode count for this season
>                   [voteAverage]                       float       season average votes
>                   [posterImgPath]                     string      season poster img url
>           [seasonsEpisodes]                           array     seasons and episodes
>               [1]                                     array       starts at 1, reflects real se number
>                   [1]                                 array       starts at 1, reflects real ep number
>                       [id]                            int         episode id
>                       [name]                          string      episode name
>                       [airdate]                       string      episode air date
>                       [overview]                      string      episode overview/plotoutline
>                       [runtime]                       int         episode runtime in min
>                       [seasonNumber]                  int         season number (equal to array index)
>                       [episodeNumber]                 int         episode number (equal to array index)
>                       [imgStillPath]                  string      episode still image url
>           [watchProviders]                            array       all watchproviders per country
>               [AE] array                                          iso 3166 country code
>                   [link]                              string      TMDb url with watchproviders
>                       [buy] array
>                           [0] array
>                               [providerId]            int         watch provider id
>                               [providerName]          string      watch provider name like Google
>                               [imgLogoPath]           string      watch provider logo img url
>           [reviews]                                   array       Reviews written by users
>               [0] array
>                   [id]                                string      Review id?
>                   [author]                            string      review author
>                   [content]                           string      review content