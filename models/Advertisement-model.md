## Advertisement model

- interface IReview: contains useful properties for reviews
  - title
  - tenandId
  - descripttion
  - vote

- interface IAdvertisement: contains the properties for the Advertisement class
  - landlordId
  - propertyId
  - reviews

- class Advertisement:
  - The class implements the IAdvertisement interface, has a private constructor to not directly instantiate the class and a static Build () method to 
    invoke the class

