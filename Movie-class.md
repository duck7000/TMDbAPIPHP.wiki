### Description of the working
You can use this class to get data from a specific movie on TMDb API<br>

### Calling the class
* @note id is always int<br>
`$tmdb = new \Tmdb\Movie(3021);`

### Calling fetchMovieData()
`$results = $tmdb->fetchMovieData();`

### Results
* @return array
>           [id]                                        int         TMDb id
>           [imdbId]                                    string      IMDb id
>           [wikidataId]                                string      wikidata id
>           [title]                                     string      title
>           [originalTitle]                             string      originalTitle
>           [overview]                                  string      plotoutline
>           [originalLanguage]                          string      original language
>           [releaseDate]                               string      release date
>           [releaseDates]                              Array       release dates (incl certifications)
>               [0] array
>                   [iso3166]                           string      iso 3166_1 country code
>                   [countryName]                       string      country name
>                   [releaseDates]                      array       release dates info
>                       [0] array
>                           [certification]             string      certification
>                           [note]                      string      notes
>                           [type]                      string      release type like theatrical
>                           [releaseDate]               string      release date (2007-01-14)
>                           [descriptors]               array       descriptors? (always empty, no idea)
>                           [iso639]                    string      iso 639_1 language code
>           [runtime]                                   int         runtime in min
>           [tagline]                                   string      tagline
>           [originCountry]                             array       original countries
>               [0]                                     string      country name
>           [spokenLanguages]                           array       spoken languages
>               [0] array
>                   [iso639]                            string
>                   [name]                              string
>                   [englishName]                       string
>           [genres]                                    array       genres 
>               [0] array
>                   [id]                                int         genre Id
>                   [name]                              string      genre Name
>           [status]                                    string      like released or in_production
>           [adult]                                     bool        adult content
>           [revenue]                                   int         total amount of income
>           [budget]                                    int         total amount of budget
>           [homepage]                                  string      homepage url
>           [popularity]                                float       popularity rank
>           [voteCount]                                 int         total vote count
>           [voteAverage]                               float       average vote rating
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
>           [videos]                                    array       video urls like trailer or featurette
>               [Trailer] array
>                   [0] array
>                       [tmdbVideoId]                   int         TMDb video Id
>                       [name]                          string      video name
>                       [key]                           string      video id (like youtube id)
>                       [site]                          string      video source website
>                       [size]                          int         video size like 720 or 1080
>                       [official]                      boolean     official video/trailer true or false
>           [keywords]                                  array       keywords
>               [0] array
>                   [id]                                int         keyword Id
>                   [name]                              string      keyword Name
>           [recommendations]                           array       Recommended titles
>               [0] array
>                   [id]                                int         TMDb id
>                   [title]                             string      title name
>                   [originalTitle]                     string      original name
>                   [releaseDate]                       string      release date
>                   [voteAverage]                       float       average vote count
>                   [imgPath]                           string      poster image url
>           [cast]                                      array       cast members
>               [0] array
>                   [id]                                int         TMDb person id
>                   [name]                              string      cast name
>                   [originalName]                      string      cast original name
>                   [imgPath]                           string      cast image url
>                   [character]                         string      cast character
>                   [castId]                            int         cast id
>                   [creditId]                          string      cast credit id
>                   [order]                             int         cast order of appearance/importance?
>           [crew]                                      array       crew like directing, writing
>               [directing]                             array       indexed by department camelCase
>                   [0] array
>                       [id]                            int         TMDb person id
>                       [name]                          string      crew member name
>                       [originalName]                  string      crew member original name
>                       [imgPath]                       string      crew member profile img url
>                       [creditId]                      string      crew member credit id
>                       [job]                           string      crew member job description
>           [watchProviders]                            array       all watchproviders per country
>               [AE]                                    array       iso 3166 country code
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