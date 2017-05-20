**MovieTag** helps you discover new movies, keep track of the ones you watched, share your opinion and design a schedule for you to watch movies near you. 

Possibly use GraceNote Developer’s API to get movie theaters/schedule according to a zip code and another API (maybe unofficial IMDb) to provide movie information. 

A problem I need to solve is how to create an efficient movie schedule for users, and I believe I can solve this by using the greedy algorithm. Another problem that I need to solve is how to keep track of commenting/likes/dislikes for each comment of specific movies and I believe I can solve that through database enforcements. 

A user role would be a reviewer. They can search and read descriptions of a movie. If they have an account, they can also review the movie by rating and commenting. They can also keep track of the movies they seen or have not seen. A reviewer with an account are also provided an efficient schedule to watch movies at a theater based on their selections. 
An anonymous user can log in, register, or search and read descriptions of a movie.
An administrative user list, create, remove, and update reviewers. 
Other possible users can be actors and directors. They would be able to comment/like/dislike on other user’s (reviewers, actors, directors) comments. They can also search and read descriptions of a movie, as well as leave a rating/comment about the movie. They can also create a community comment group for their fans, and allow fans to follow them. 

Users can connect with other users by liking/disliking/commenting on user comments and by being able to view certain user info. 

Domain objects include movies, the actors of the movie, the directors of the movie, the genre/category of the movie, the comments of the movie, theaters, 

The user relations with domain objects include user commenting/liking/disliking movies and comments of the movie. The users can also add/remove movies from their lists. Follow actors/directors. User’s zip code(location) creates a list of theaters near them

The relation between domain objects include a movie having actors and directors, a director/actor producing/acting in movies, movies having comments, genre containing many movies, zip code containing many theaters, theater containing movies


