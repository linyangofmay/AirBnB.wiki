CloudBnB Redux State Shape
    store - {
     

    session:{
       firstName, 
       lastName, 
       email,
       username, 
       password
   }, 

       allSpots:
       {
       "Spots":

       [{address, city, state, country, lat, lng, name, description, price, imageurl}]
       },
        
      singleSpot:{
        spotData,
        Images:[{imagesData}],
        Owner:{OwnerData},
      
      },


       spotReviews:
       {Reviews:[
        {
         reviewData,
         User:{userData},
         Images:[imagesData],
         }
        ]
        },

       userReivews:{
       "Reviews" :[ {
        reviewData,
        User:{ userData },
        Spot:{spotData},
        Images:[imagesData],
       }
       ]
       }
}

 
}


