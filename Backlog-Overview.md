Here are some backlog items

## Administrative table tools. eg. '/admin'
The basic idea of table tools is that an admin should be able to edit any of the data in our core tables ( location, shelter, user_info, reservation )
- able to edit shelter & location
- able to edit user info
- able to edit reservations

## Reservations
Create Reservation API for use from front end 
get, post, delete
- /reservation?shelterID=x ( get ) gets reservations for a shelter 
- /reservation             ( post ), creates a reservation
- /reservation/x           ( delete ), deletes a reservation ( passes in reservationID )

## User Login & Registration Process
see guidelines on [User Registration](https://github.com/Ilya-Polyakov/ShelterConnect/wiki/User-Types,-User-Registration) page 
This may get easier if we pull in a starter project that provides some user management out of the box.

## Shelter Interface
- Allow individual shelters to provide bed data. 
Mockup is in version control, and [here](http://embed.plnkr.co/TJn1DTzmAkKAa4BB8Rai/)