Add CRC cards for each class.

- Current iteration is based on the codebase built upon previous conceptual CRC cards
- New Class Categorization is based on the codebase's file structure or MVC
- Class names marked with asterisk (*) are classes to be implemented OR may be refactored as the group wants / should expect to be updated very frequently during development
- Responsibilities marked with a (+) at the beginning are related to the WOW Factors that haven't been confirmed yet
- Note: does not include test classes or interfaces

---
## Actors

#### User/Entrant*
| Responsibilities | Collaborators |
|---|---|
| Storing a User's profile data | Profile |
| Store user uploaded profile images |  |
| Store a list of a User's current Reservations |  |
| Store a User's past reservations (history) | 

#### Profile*
| Responsibilities | Collaborators |
|---|---|
| Displays a User's information stored in the corresponding User class | User |
| Allows Users to change info on their profile | Reservation |
| Allow Users to adjust reservation preferences |  |
| Allow Users to delete their User Profile if they wish | |
| (+) Allow a User to adjust their accessibility preferences | |


#### Owner/Host*
| Responsibilities | Collaborators |
|---|---|
| Hold a list of Campsites an Owner has posted | Campsite |
| Allow Owners to make public postings of Campsites on the app |  |
| Allow Owners to make adjustments to their Campsite Postings | 

#### Admin*
| Responsibilities | Collaborators |
|---|---|
| Moderate the app with the ability to browse and delete profiles/campsites/images | User |
| Grant special permissions to Admin Users (browse, delete, create, update, etc.) | Campsite |
| Inherit User or Owner class attributes/methods if desired |  |

---
## Model Classes

#### Campsite (Data Class)
| Responsibilities | Collaborators |
|---|---|
| Store all information pertaining to a Campsite | Owner |
| Store Campsite Image | Map* |
| Allow modification by a Campsite Owner | CampsiteForm |


#### DateAvailability (Data Class)
| Responsibilities | Collaborators |
|---|---|
| Store start and end dates for Filters OR Campsite Postings | Campsite |
| Allows easy compatibility with database | FirestoreReservationRepository |

#### Filters (Data Class)
| Responsibilities | Collaborators |
|---|---|
| Stores a User's chosen filters when searching for Campsites | User |
| Is separate for organization purposes | FirestoreCampsiteRepository |

#### Reservation (Data Class)
| Responsibilities | Collaborators |
|---|---|
| Store all information of a User's booking for a Campsite posting | Campsite |
| Exports a CSV file of the Reservation* | FirestoreReservationRepository |
| (+) May contain the contact info of the Owner for a particular reservation | CampsiteViewModel |

#### CampsiteForm (Data Class)
| Responsibilities | Collaborators |
|---|---|
| Format all info of a Campsite into text form for displaying purposes | Campsite |
| Omits empty values if they exist |  |


---
## Repository

#### FirestoreCampsiteRepository
| Responsibilities | Collaborators |
|---|---|
| Stores all current Campsites posted by Owners | Campsite |
| Associate Lottery objects to corresponding Campsite Postings* | Owner |
|  | Lottery* |

#### FirestoreReservationRepository
| Responsibilities | Collaborators |
|---|---|
| Stores all User Reservations & info for a Campsite Posting | Reservation |
| Adds/Removes User Reservations | DateAvailability |
| Associate Reservation objects to corresponding Users | 

---
## View (categorized as ViewModels)

#### CampsiteViewModel
| Responsibilities | Collaborators |
|---|---|
| Displays Campsites currently posted by Owners | Campsite |
| Allows Users to choose filters for campsites | Filters |
| Allows Owners to add/edit Campsite Postings | FirestoreCampsiteRepository |
| Displays Reservations for Users | FirestoreReservationRepository |

---
## Site (To be implemented)

#### Map*
| Responsibilities | Collaborators |
|---|---|
| Provide a geographical layout of campsites relative to User location | Campsite |
| Show highlighted paths for directions between Users and a particular Campsite | User |
| (+) Display a User's current reservations in addition to the geographical layout |  |

#### Lottery*
| Responsibilities | Collaborators |
|---|---|
| Communicates with the User their Lottery Status (win/lose) via notification | User |
| Allow Users to join corresponding waitlist | Waitlist |
| Allow Users to leave corresponding waitlist and optionally indicate a reason | 
| Allow access to Campsite via QR code |  |
| Randomly choose Users from list when time window closes |  |

#### Waitlist*
| Responsibilities | Collaborators |
|---|---|
| Store a list of Users interested in a particular campsite | User |
| Only allow Users to join according to the time block established by the Owner | Owner |

#### ReservationList*
| Responsibilities | Collaborators |
|---|---|
| Store & Display all current reservations for a User and their statuses | Reservation |
| Represent current and past reservations | User |
---

## Communication (to be implemented)

#### ReviewThread*
| Responsibilities | Collaborators |
|---|---|
| Allow Users to give a rating of a particular Campsite | User |
| Allow Users to start threads / reply to a thread about a Campsite |  |
| (+) Allow Users to react in threads|  |

#### OwnerChat* 
| Responsibilities | Collaborators |
|---|---|
| Allow Users to communicate with Owners | User |
| Store chats with Owners for a particular User | Owner |
| Allow Admin to view all OwnerChats | Admin |


