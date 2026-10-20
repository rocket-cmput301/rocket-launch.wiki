Add CRC cards for each class.

- Current iteration is just based on the Figma UI and User Stories.
- Class names marked with asterisk (*) are proposed classes that may be refactored as the group wants / should expect to be updated very frequently during development
- Responsibilities marked with a (+) at the beginning are related to the WOW Factors that haven't been confirmed yet


## To Be Categorized

#### DashboardView*
| Responsibilities | Collaborators |
|---|---|
| Display all actions an Actor can do depending on their role | User |
| Display the actor's role at the top of the screen |  |

---
## Actors

#### User/Entrant
| Responsibilities | Collaborators |
|---|---|
| Storing a User's profile data | Profile |
| Store user uploaded profile images |  |
| Store a list of a User's current Reservations |  |
| Store a User's past reservations (history) | 

#### Profile
| Responsibilities | Collaborators |
|---|---|
| Displays a User's information stored in the corresponding User class | User |
| Allows Users to change info on their profile | Reservation |
| Allow Users to adjust reservation preferences |  |
| Allow Users to delete their User Profile if they wish | |
| (+) Allow a User to adjust their accessibility preferences | |




#### Owner/Host
| Responsibilities | Collaborators |
|---|---|
| Hold a list of Campsites an Owner has posted | Campsite |
| Allow Owners to make public postings of Campsites on the app |  |

#### Admin
| Responsibilities | Collaborators |
|---|---|
| Moderate the app with the ability to browse and delete profiles/campsites/images | User |
| Grant special permissions to Admin Users (browse, delete, create, update, etc.) | Campsite |
| Inherit User or Owner class attributes/methods if desired |  |


---
## Site 

#### Map
| Responsibilities | Collaborators |
|---|---|
| Provide a geographical layout of campsites relative to User location | Campsite |
| Show highlighted paths for directions between Users and a particular Campsite | User |
| (+) Display a User's current reservations in addition to the geographical layout |  |

#### Campsite
| Responsibilities | Collaborators |
|---|---|
| Store/Display campsite capacity, tags, price, availability time, etc. | Map |
| Store/Display campsite image | Waitlist |
| Allow Users to join corresponding waitlist |  |
| Allow access to Campsite via QR code |  |

#### CampsiteFilterController*
| Responsibilities | Collaborators |
|---|---|
| Allow Users to narrow down campsites using filters | User |
|  | CampsiteDB |
|  | Campsite | 

#### CampsiteFilterView*
| Responsibilities | Collaborators |
|---|---|
| Displays filtered list of the Campsites | CampsiteFilterController |
| Displays User's filters chosen at the top | User |
| (+) Displays a Match Score calculated by a User's filters | |



#### CampsiteDB*
| Responsibilities | Collaborators |
|---|---|
| Store all current Campsites posted by Owners  | Campsite |
| Associate Waitlist objects to corresponding Campsite objects | Lottery |

#### CampsiteDBConnector*
| Responsibilities | Collaborators |
|---|---|
| Connects to Firestore Database | CampsiteDB |

#### Lottery
| Responsibilities | Collaborators |
|---|---|
| Communicates with the User their Lottery Status (win/lose) | User |
| Allows Users to leave Lottery if they wish and optionally indicate a reason |

#### LotteryWaitlist*
| Responsibilities | Collaborators |
|---|---|
| Store a list of Users interested in a particular campsite | User |
| Add and remove Users from the list as they desire | Campsite |
| Only allow Users to join according to the time block established by the Owner | Owner |
| Randomly choose Users from list when time window closes (communicates with Lottery class) | Lottery |


#### Reservation
| Responsibilities | Collaborators |
|---|---|
| Display info of a particular campsite reservation | Campsite |
| Store status of reservation (Open, Closed, Confirmed)| Lottery |
| Store associated User of the reservation | User |
| Allow Users to download a .CSV file of the Reservation | Owner |
| (+) Allow Users to Contact the Owner of a particular Reservation |  |

#### ReservationList*
| Responsibilities | Collaborators |
|---|---|
| Store & Display all current reservations for a User and their statuses | Reservation |
| Represent current and past reservations | User |

---

## Communication



#### ReviewThread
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