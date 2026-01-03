### Description of the working
You can use this class to get contents of a collection based on a collection Id<br>
@Note: results are cached (if useCache is enabled in config)

### Calling the class

`$tmdb = new \Imdb\Collection();`

### Calling fetchCollection($tmdbId)
`$results = $tmdb->fetchCollection("10");`<br>

### fetchCollection($tmdbId) parameter

* $tmdbId (string|int): input collection Id (example found by Search class)<br>

### Results

@return array<br>
>           [collectionId]                              int         collection id
>           [collectionName]                            string      collection name
>           [collectionOverview]                        string      collection overview text
>           [imgUrl]                                    string      poster img url
>           [collectionParts] =>                        Array()     collection content
>               [0] => Array()
>                   [id] => 11                          int         content item id
>                   [title] => Star Wars                string      content item title
>                   [originalTitle] => Star Wars        string      content item original title
>                   [overview] =>                       string      content item overview text
>                   [imgUrl] =>                         string      content item poster img url
>                   [releaseDate] => 1977-05-25         string      content item release date
>                   [mediaType] => movie                string      content item media type