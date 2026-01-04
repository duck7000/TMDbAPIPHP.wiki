Welcome to the TMDbAPIPHP wiki!

Here you can find info about every class and every method.<br>
It includes details about return arrays to make output easy to understand<br><br>
**@Note** For this to work you need a bearer token from tmdb API (not api key!) so you have to make an TMDb account to get bearer token<br>
**@Note** Results from all methods (except Search Class) are cached and if useCache and storeCache are enabled in config.<br><br>


### Main Classes and Methods

Search For title, person, tv, keyword, company and collection
```php
$Tmdb = new \Tmdb\Search();
$results = $Tmdb->textSearch("1408");
```
Search For externalId:
```php
$Tmdb = new \Tmdb\Search();
$results = $Tmdb->externalIdSearch("tt0450385"); // tt and nm are supported
```
For Movie:
```php
$title = new \Imdb\Movie("3021");
$results = $title->fetchMovieData();
```
For Person:
```php
$person = new \Imdb\Person("3036");
$results = $person->fetchPersonData();
```
For Tv series:
```php
$tv = new \Imdb\Tv("66788");
$results = $tv->fetchTvData();
```
