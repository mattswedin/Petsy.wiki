# Frontend Routes

* `/`
    * Splash
* `/login` (auth)
    * SessionForm
* `/signup` (auth)
    * SessionForm
* `/feed`
    * PetIndex
    * PetIndexItem
* `/users/:userId` (protected)
    * ProfileComponent
    * PetIndex
    * PetIndexItem
    * ReviewIndex
    * ReviewIndexItem
* `/pets/new` (protected)
    * PetForm
* `/pets/:petsId`
    * PetsShow
* `/pets/:petId/edit` (protected)
    * PetForm
* `/reviews/new` (protected)
    * ReviewForm
* `/reviews/:reviewId`
    * ReviewShow
