This project is a way for me to use my (Firebird) database in a more flexible way, regardless of the status of PVD.

The existing firebird database format will be supported as a legacy, but there are things that need to be changed.  

Example 1 is the video resolution.  This is currently stored as "1024X768" as text.  When you sort or group by resolution, the sort order is incorrect.  "1024x768" will be displayed before "800x600".

Example 2 is the file information.  Each movie has only 1 file association and the first file is used to create the video and audio information.  If you have dvd extras, outtakes, trailers or different cuts (uncut, theatrical, director, etc.) that differ from the main movie, that information is not displayed per file.

Example 3 is the whole TV series issue.  People aren't properly associated with the episodes (no role) and if you optimize the database, it will delete them.

Example 4 is the grouping of movies (ie. James Bond) under a single header.