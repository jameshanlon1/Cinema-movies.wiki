

Cinema-Movies App Wiki Page

Introduction
The Cinema-Movies App is a web-based application that allows users to browse and search for movies. The app provides CRUD (Create, Read, Update, Delete) functionality and a mutable set for actors. It also allows the user to mark a movie as currently showing in a cinema or not. The app uses JSON for persistence.

Functionality

Create
The Create function allows the user to add a new movie to the app. The user can provide the movie title, rating, category, and a list of actors. The app will then add the new movie to the database.

Read
The Read function allows the user to browse and search for movies. The user can view a list of all movies, search for a movie by title , and filter the movies based on whether they are currently showing in a cinema or not.

Update
The Update function allows the user to modify an existing movie. The user can update the movie title, rating, category, and the list of actors.

Delete
The Delete function allows the user to remove a movie from the app. The user can select the movie they want to delete, and the app will remove it from the database.

Mutable Set for Actors
The app allows the user to add and remove actors from a movie. The mutable set ensures that the same actor is not added multiple times to the same movie.

Boolean for Movie in Cinema
The app allows the user to mark a movie as currently showing in a cinema or not. This information is stored as a boolean value in the movie record.

Persistence with JSON
The app uses JSON for persistence. The data is stored in a JSON file, and the app reads and writes to this file to maintain the state of the app.

Conclusion
The Cinema-Movies App provides users with a simple and easy-to-use interface for browsing and searching for movies. It provides CRUD functionality, a mutable set for actors, and a boolean value for whether a movie is currently showing in a cinema or not. The use of JSON for persistence ensures that the app maintains its state across sessions.
