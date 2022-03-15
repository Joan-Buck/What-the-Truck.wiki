### Root
Root {
session: { user: User | null },
foodTrucks: FoodTruck | undefined,
reviews: Review | undefined
}

### Session
* sessionReducer
* initialState = { users: {} }
* User {
  id: number
  username: string
  email: string
  firstName: string
  lastName: string
  }


### FoodTrucks
* foodTruckReducer
* initialState = { foodTrucks: {} }
* FoodTruckImage {
  id: number,
  ownerId: number
  truckId: number
  url: string
  createdAt: Date
  updatedAt: Date
  }
* FoodTruck {
  id: number,
  ownerId: number
  name: string
  address: string
  city: string
  state: string
  zipCode: string
  cuisine: string
  Price: string
  openHours: string
  closeHours: string
  lat: decimal
  long: decimal
  images: FoodTruckImage[]
}


### Reviews
* reviewReducer
* initialState = { reviews: { } }
* Review {
  id: number,
  userId: number,
  username: string,
  truckId: number,
  rating: number,
  content: string,
  createdAt: Date
  updatedAt: Date
}
