We are using two different tables for our database. We have a userSchema and a tripSchema. The user table has a name, a username that must be unique and a password that is hashed so that it is harder to hack. our trip table has an array of users so that in the future you will be able to add other peoples trips to your dashboard. This will make it so that you can see trips that you are interested in when you first login to the ride board. The table also contains a destination. We chose to have all leaving points be from Provo since this is a ride board for BYU students. We have also included leaving and returning dates, as well as a section for contact information, and a description section. We also chose to include the number of seats that your car can hold. 
 
USERS

// User info, with items owned by that user
var userSchema = new Schema({
  name: String,
  username: {type: String, index: true, unique: true},
  password_hash: String,
});

TRIPS

// Trip schema
var tripSchema = new Schema({
    users: [{type: ObjectId, ref: 'users'}],
    destination: String,
    leaving: Date,
    returning: Date,
    contact: String,
    description: String,
    seats: Number,
});