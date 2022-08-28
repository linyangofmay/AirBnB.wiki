Welcome to the AirBnB wiki!

User Authentication
            .1 New users can create an account with a username , email address and password. Submitting with invalid data, users will be 
             informed about the invalidations. 
            . New users can log in as a demo user. 
            . Only the logged-in users can access create/edit spots and create/edit reviews. 



Feature: 1) Spots : CloudBnB is a platform for posting house renting information.
             Every user who has a place to rent can create their own 
             spots on our website. Every user who is looking for a place during traveling or during moving transition time can look up our 
             website to find an ideal place. 
            Create(post): Every user who has a place to rent can create their own spots on our website
            Read (get): There is an explore page for unauthenticated user. They can also check for the details of the spots. For logged-in 
            users they are able to see the list of the houses hosted by themselves. 
            Update (put): Only the authenticated host can update the spot information. 
            Delete (delete): Only the authenticated host can delete the spot information. 

         2) Reviews : CloudBnB provides the review platform for the users to leave the comments. 
            Create (post): Users can leave a review for a spot. 
            Read  (get): All the users can read the reviews left by other users. 
            Delete (delete): Only the users who created the reviews are eligible to delete it. 