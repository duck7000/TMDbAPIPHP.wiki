### Description of the working
You can use this class to search on TMDb API<br>
Search on specific types is also supported like movie or tv<br>
$searchTypes default: "multi" (search within all types<br>
Only $searchTerm is mandatory, other parameter is optional<br>
@Note Results are NOT cached

### Calling the class

`$tmdb = new \Tmdb\Search();`

### Calling textSearch
`$results = $tmdb->textSearch("$searchTerm", $searchTypes, $includeAdult);`

### Search parameters

* $searchTerm   string input search string including double quotes<br>
* $searchTypes  string input search type, if called without this parameter multi is used<br>
                default: "multi" (search within all supported types)<br>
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

### imdbToTmdb<br><br>

Convert imdbdId to tmdbId<br>
**@Note** Only IMDB **tt** and **nm** are supported!<br>
**@Note** results are cached!<br><br>
* @param string $imdbId imdbid like "tt0450385"

`$results = $tmdb->imdbToTmdb($imdbId);`

### Results

@return int|false int if found, false otherwise