### Description of the working
You can use this class to search on TMDb API<br>
Search on specific types is also supported like movie or tv<br>
$searchTypes default: "multi" (search within all types<br>
Only $searchTerm is mandatory, other parameter is optional<br>
@Note Results are NOT cached

### Calling the class

`$tmdb = new \Imdb\Search();`

### Calling textSearch
`$results = $tmdb->textSearch("$searchTerm", $searchTypes, $includeAdult);`

### Search parameters

* $searchTerm   string input search string including double quotes<br>
* $searchTypes  string input search type, if called without this parameter multi is used<br>
*                      default: "multi" (search within all supported types)<br>
* $includeAdult bool default: true, include adult results or not<br>
* $searchTypes values:<br>
>       tv
>       movie
>       person
>       keyword
>       company
>       collection
>       multi

### Results

@return Title[] array of Titles<br>
     array[]
>           [id]                string      imdbid from the found title
>           [originalName]      string      originalTitle from the found title
>           [name]              string      title from the found title
>           [date]              string      year or year span from the found title
>           [type]              string      titleType from the found title
>           [adult]             bool        include adult: true or false
>           [imgUrl]            string      image url from the found title

### externalIdSearch<br><br>

Basically this method is to translate imdbd id to tmdbid<br>
**@Note** Only IMDB **tt** and **nm** are supported!<br><br>
* @param string $externalId imdbid like "tt0450385"

`$results = $tmdb->externalIdSearch("tt0450385");`

### Results

@return array or empty array() if not found<br>
     array[]
>           [id]                string      TMDb id from the found title
>           [type]              string      titleType from the found title