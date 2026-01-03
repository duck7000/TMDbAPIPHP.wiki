### Description of the working
You can use this class to get detailed info of a company based on a company Id<br>
@Note: results are cached (if useCache is enabled in config)

### Calling the class

`$tmdb = new \Imdb\Company();`

### Calling fetchCompany($tmdbId)
`$results = $tmdb->fetchCompany("1");`<br>

### fetchCompany($tmdbId) parameter

* $tmdbId (string|int): input company Id (example found by Search class)<br>

### Results

@return array<br>
>           [id]               int         company id
>           [name]             string      company name
>           [description]      string      company description text
>           [headquarters]     string      company headquarter location
>           [homepage] =>      string      company homepage url
>           [originCountry]    string      company origin country
>           [parentCompany]    string      company parent company
>           [logoImgUrl] =>    string      company logo image url