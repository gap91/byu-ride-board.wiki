The BYU Ride Board is a simple ride board for round-trip driving excursions leaving from and returning to the Provo area. The idea is for this web app to be the basis for an application that could be hosted by BYU in the future. 

**Functionality Implemented:**
* Home Page - displays information about the app and links to login and register.
* Login & Register functions
* Dashboard
* Create Form - allows for new trips to be created
* Search Form - simple trip search with date and distance delimiters

**Homepage:**
The homepage displays a simple description of the app. It also has a link to this wiki and a short disclaimer making sure we the creators are not liable for any mishaps.

**Dashboard:**  
The dashboard is a component that displays a welcome message and then all trips for a user. If a user has not trips (upon first registering) the dashboard displays the welcome message along with an invitation to search trips or create trips.

**Create Form:**
The create form displays a form requiring users to enter information to create a new trip. The form does not allow for empty fields. In the leaving field it does not allow for dates before the current date. The final field number of seats does not allow for numbers below 0. Upon submission the form checks for a return date after the leave date and does not allow submission if the criterion is not met. The create form uses alerts to notify users of the status of the creation of their trip.

**Search Form:**
The search form has three fields to designate a destination, to designate results within a certain mile radius, and to designate a "leave by" date. The leave by date is the only optional field. Upon submit the search gets all trips and checks for trips matching the search criterion using the Google Maps Distance Matrix API for the mile radius check. The search form uses alerts to notify users of the status of their query.  

