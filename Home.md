Welcome to the filterflix wiki!

## Available resources:

* MOVIES

  * `/movies/upcoming/` - Returns a list of upcoming movies;
  * `/movies/toprated` - Return a list of top rated movies;
  * `/movies/{id}` - Returns information about a single movie;

* GENRES
  * `/genres/` - Returns a list of movie genres;
  * `/genres/{id}` - Returns information about a single movie genre;

* VIDEOS

  * `/videos/{movie_id}` - Return a list of videos associated with the given movie

* ADDITIONAL PARAMETERS:
  * To paginate a resource, pass the `page` Query String parameter
    * Example: `/movies/upcoming?page=2`
