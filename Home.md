<h2>VDOS - Video Database, Open Source</h2>

<b><u>Description</u></b><br />
A scripted, open source project to collect, store and display video information.

<b><u>Features</u></b>
<ul>
 <li>Vaporware - at the moment there's NOTHING.  I won't post any code until there is basic functionality:
  <ul>
   <li>Display database
   <li>Sort displays
   <li>Edit / Import data
   <li>Solid code base to build from (ie. ability to control any of the above from a user interface, and provide future enhancements without major changes).
 </ul>
 <li>Zero install (download the VDOS files into a directory)
 <li>The (Civet) server can be configured as a service that starts with Windows, so it's always available from a browser BOOKMARK without starting the server.
 <li>Run locally, from Network (may require configuration, to be investigated), DVD or USB drive
 <li>Use your default web browser
</ul>

<b><u>Project Tools</u></b>
<ul>
 <li>Civet-Web (or any other web-server).
 <li>PHP
 <li>JQuery
 <li>Firebird embedded database client
  <ul>
   <li>I'd like to support Sqllite and Mysql (or the "public" version, Maria DB) "someday".
  </ul>
 <li>Future
  <ul>
   <li>Mediainfo
   <li>FFMpeg
 </ul>
</ul>

<b><u>Important Notes</u></b>
<ul>
 <li>This program has direct access to the database.  If you download an update from anywhere other than here, you take an increased chance of problems.
 <li>Any code submitted to the project will be subject to my approval before being made available as part of the distribution.
 <li>Using a server, this program can execute system commands (access system files, rename, delete, etc.).  Again, be sure of your source.
 <li>The code is intended to run on your home computer, not on the internet.  The internet requires much more security than is provided by this program.  That said, you can run this code on the internet, to share with friends and family, but you need to put the code in a password protected directory so only the people you allow will have access.
 <li>To date, I've only written a few small test cases (as proof of concept).  Production coding has not begun at this point.  I will hold back until the code REQUIRES ME to write it.  That's how I'll know I have it "right". 
 <li>NOTE: Over 6 months in and I've only just decided on the platform.  I'm not in a hurry, but when I have everything in place, it will happen fast.
</ul>