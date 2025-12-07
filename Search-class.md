### Description of the working
You can use this class to search on TMDb API<br>
Search on specific types is also supported like movie or tv<br>
$searchTypes default: "multi" (search within all types<br>
Only $searchTerm is mandatory, other parameter is optional<br>

### Calling the class

`$tmdb = new \Imdb\Search();`<br>
`$results = $tmdb->textSearch("$searchTerm");`

### Search parameters

* $searchTerm: input search string including double quotes<br>
* $searchTypes: input search type<br>
$searchTypes default: "multi" (search within all supported types)<br>
$searchTypes values:<br>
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
>           ['id']                string      imdbid from the found title
>           ['originalName']      string      originalTitle from the found title
>           ['name']              string      title from the found title
>           ['date']              string      year or year span from the found title
>           ['type']              string      titleType from the found title
>           ['imgUrl']            string      image url from the found title

### externalIdSearch // IMDb only!

`$results = $tmdb->externalIdSearch("tt0450385");` // only tt and nm are supported

### Results

@return array or empty array() if not found<br>
     array[]
>           ['id']                string      TMDb id from the found title
>           ['type']              string      titleType from the found title