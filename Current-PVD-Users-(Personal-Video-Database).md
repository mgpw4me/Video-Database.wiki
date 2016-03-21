This project is a way for me to use my (Firebird) database in a more flexible way, regardless of the status of PVD.

The existing firebird database format will be supported as a legacy, but there are things that need to be changed.

<b>Example 1</b> is the video resolution.  This is currently stored as "1024X768" as text.  When you sort or group by resolution, the sort order is incorrect.  "1024x768" will be displayed before "800x600".

<b>Example 2</b> is the file information.  Each movie has only 1 file association and the first file is used to create the video and audio information.  If you have dvd extras, outtakes, trailers or different cuts (uncut, theatrical, director, etc.) that differ from the main movie, that information is not displayed per file, and the information is relevant only to the first file listed in the 'FILE PATH'.

<b>Example 3</b> is the whole TV series issue.  People aren't properly associated with the episodes (no role) and if you optimize the database, it will delete them.

<b>Example 4</b> is the grouping of movies (ie. James Bond) under a single header.  Can't be done 'nicely'.

<b>Example 5</b> is the run time for a movie.  PVD overwrites the IMDB run time with the actual time of the main movie (see example 2).  Other video files are ADDED TO the runtime (assuming they are part of a playlist), and the original run time is lost.  Makes it difficult to know if you have the 'most complete' version of the movie, or what version you have.

<b>Example 6</b> is a big issue for me.  Languages that have accent characters (umlauts or whatever) don't sort correctly.  'Carré Otis' should (in English) be "Carre Otis".  In other languages, it should be sorted to whatever is relevant to the language specified as the default.

<b>Example 7</b> is a limitation in PVD for multi-user databases.  Every user has the same skin, seen / wish lists, and option settings.  Installing per user resolves some of the problems, but the shared database is (mostly) designed for a single user.

<b>Example 8</b> User ratings.  Imdb and other sites just leave it to the user.  There isn't a form that you fill out and get a 'number'.  Quality of; acting in lead roles, supporting roles, cinematography, music, script, violence rating, nudity rating, language rating, etc.  Simple idea, nobody has done it.  If you give CGI a '0' and script a '10', I'm good to watch it. An intelligent interface would allow you to sort movies according to personal preference, and make sharing movies easier.  Lead-in to Example 9...

<b>Example 9</b> Custom movie lists.  You want to share movies, so you create a whole new database and delete the 'garbage' for the target person.  Example, my 85 year old parents, my sister / brother, my kids, my friends, will all have different viewing preferences.  When adding a movie, to my main database, it 'could' allow me to set profiles for who to share it with (in home networking, it might make suitable new movies available to your kids).  It's also useful if you know that a person has a 'wish' list (from the database you gave them), or if their 'viewed' list already has that title in it.