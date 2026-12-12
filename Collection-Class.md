### Description of the working
You can use this class to get contents of a collection based on a collection Id<br>

### Calling the class

`$tmdb = new \Tmdb\Collection();`

### Calling fetchCollection($tmdbId)
`$results = $tmdb->fetchCollection("10");`<br>

### fetchCollection($tmdbId) parameter

* $tmdbId (string|int): input collection Id (example found by Search class)<br>

### Results
* @return array
>           [collectionId]            int         collection id
>           [collectionName]          string      collection name
>           [collectionOverview]      string      collection overview text
>           [imgUrl]                  string      poster img url
>           [collectionParts]         array       collection content
>               [0] array
>                   [id]              int         content item id
>                   [title]           string      content item title
>                   [originalTitle]   string      content item original title
>                   [overview]        string      content item overview text
>                   [imgUrl]  b       string      content item poster img url
>                   [releaseDate]     string      content item release date
>                   [mediaType]       string      content item media type