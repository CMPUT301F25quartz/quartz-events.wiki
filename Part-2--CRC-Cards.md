## User
|**Responsibilities**  | **Collaborators** |
|------|---------|
|  • View event lists<br>• Manage their own profile | AuthenticationManager, NotificationService, ProfileDB |


## Organizer
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Create/edit/publish events (establish registration window)<br>• Generate the QR code<br>• Manage the waiting list <br>• Generate the QR code <br>• Run the draw (run the lottery, manage replacements) <br>• Send announcements to waiting list/canceled/selected groups <br>• Export attendance list | EventDB, QRCode, NotificationService, Lottery, WaitingList |

## Admin
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Browse the events/profiles<br>• Moderate/remove events, images, profiles and organizers <br>• Adhere to app policies | : EventDB, ProfileDB, NotificationLog, Authentication |

## Participant
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Browse/search/view events (through QR code)<br>• Join/leave waiting lists<br>• Accept/Decline invitation <br>• View waiting list size and status (receive notifications) | EventDB, WaitingList, NotificationService,ProfileDB, LotteryService |

## Profile
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Holds the user's identity and contact info<br>• Store the user's preferences<br>• Update the person's information <br>• Shows the user's role (organizer, admin, participant) | AuthenticationService, User (Participant, Admin, Organizer), NotificationService, ProfileDB |

## ProfileDB
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Create/store user id<br>• Update the user information<br>• Delete user profile | AuthenticatorManager, Participant, Admin, Organizer |

## Event
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Hold info about event(location, title, date, description, poster)<br>• Show event status (show capacity, if open/close)<br>• Track participants | WaitingList, EventList, EventDB, Organizer |

## EventList
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Filter the events for entrants<br>• Show the list of events<br>• Store events in DB | EventDB, Event |

##USE THIS TEMPLATE PLEASE :)
## <Class Name>
| **Responsibilities** | **Collaborators** |
|------|---------|
| • <Responsibility 1><br>• <Responsibility 2><br>• <Responsibility 3> | <Collaborator A>, <Collaborator B>, <Collaborator C> |
