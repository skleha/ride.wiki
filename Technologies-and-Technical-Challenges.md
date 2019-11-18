Ride's core functionality is accessible via a web application, with a back end built on MongoDB to save user authorization and user generated content.  The front end of the application is completed by React and Node.js technologies.

#### Backend Technical Challenges
  * **Data Storage.** The application will store ride data which, among other things, consists of a a collection of waypoints.  These waypoints will be stored in MongoDB.
  * **Data Capture and Manipulation.** In a "create ride" or "edit ride" action, ride data must be successfully retrieved from the front end and stored successfully in the database, creating a new ride object or overwriting an existing ride object. 

#### Frontend Technical Challenges
  * **Creating a ride.**  To do this there will be a map provided by the Google Maps API on the "create ride" section of the site.  The user will input start and end points.  The Google Maps API will automatically provide a route between the two points, which is likely not the route our user wishes to show.  The user will drag the drawn route to the specific roads and landmarks and waypoints that our user wishes to feature.  The user will be able save this custom route between start and end points.
  * **Editing a ride.**  Users will be able to edit a ride using the similar interface as creating a ride, dragging and dropping parts of the old route to newly desired route.
  * **Showing a ride.**  Ride data must be accessed successfully from the MongoDB database, organized on a map along with its route for display.
  * **Searching Rides.** Users will search for rides using text strings corresponding to locations on a map.  The search feature will render a map of the searched locale along with all the rides present in that area.
  