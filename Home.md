Nashville Chicken Adventure! 
Concept-This web application will provide a directory of hot chicken restaurants in Nashville.  Users can register and track their progress towards going to every hot chicken restaurant.  There will be a progress bar that tracks a user’s progress and a leaderboard which tallies the number of restaurants visited and the number of reviews that they have written.

Technologies-node, express, mysql, handlebars, openmenu api (axios/ajax call), google maps api, Passport.js

Division of Labor-
Denise: Front-end lead including handlebars, decision on frontend framework
John: SQL, Passport (authentication) Lead, 
Rob: API call to get Open Menu data to throw into SQL, Passport(authentication), User Progress bar
Brian: Google Maps development, render 
BackEnd People: Routes

Routing-
Get Routes-
•	Homepage-GETs the database of hot chicken restaurants
•	User Page-GETs the hot chicken restaurants that the user has visited along with the dynamic “progress” data for that user.
POST Routes-
•	POST-User Registration-adding them to the database
POST Routes-
•	Updating user record with visited hot chicken restaurant
DELETE Routes-

External API- Our tool will serve the list of hot chicken restaurants that are included in our site’s database.  This allows external input of new/emerging hot chicken restaurants or restaurants with a new permanent hot chicken entrée.


Non-MVP-
•	Option to choose a vegetarian path and look at hot tofu restaurants in Nashville.  
•	Leaderboard
•	Add functionality to add comments to restaurants
•	Different/Expandable Leaderboards


