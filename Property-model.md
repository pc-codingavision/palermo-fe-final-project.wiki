**Property model**

    Interface IAddress:

      *  line1: Street, house, number
      *  line2: optional
      *  city: 
      *  postalCode: number | string
      *  country: 


   Interface ILandlordName: 

     *  first
     *  middle: optional
     *  last


   Interface IFacilities: 

     *  tv: boolean
     *  wifi: boolean
     *  breakfastIncluded: boolean
     *  parking: boolean
     *  kitchen: boolean
     *  shower: boolean
     *  bath: boolean


   Enum Toilet:

     *  inside = the toilet is inside the room,
     *  outside = the toilet is outside from the room,
     *  shared = the toilet is shared with other guests,

   Enum Category:

     *   SINGLEROOM,
     *   APARTMENT,

  Interface IProperty:
 
    *  id: id of the property
    *  address: IAddres - address of the property
    *  propertyName 
    *  landlordName: ILandlordName - name of the landlord
    *  category: Type of the accomodation
    *  rooms: number of rooms inside the property
    *  beds: number of beds inside of the room
    *  mq: mq of the room
    *  description
    *  facilities: IFacilities
    *  toilet: where is the toilet
    *  numberOfToilet: Number of bathrooms in the apartment 
    *  imagePath
    *  availability: Landlord can decide to open or close the availability
    *  review
    *  vote

