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
| • Create/store user id<br>• Update the user information<br>• Delete user profile | AuthenticationManager, Participant, Admin, Organizer |

## Event
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Hold info about event(location, title, date, description, poster)<br>• Show event status (show capacity, if open/close)<br>• Track participants | WaitingList, EventList, EventDB, Organizer |

## EventList
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Filter the events for entrants<br>• Show the list of events<br>• Store events in DB | EventDB, Event |

## EventDB
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Manage information/subcollection for an event (id, event, info)<br>• Store all the events and their status | Event, AuthenticationManager, EventList |

## WaitingList
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Add or remove participants<br>• Show the current count/capacity using registration window | Event, EventDB, Lottery, Organizer, Participant |

## AuthenticationManager
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Manage user login and sign up<br>• Create a default user profile (on first login)<br>• Handle sign out<br>• Validate roles (being an organizer, participant, admin) | ProfileDB, User, EventDB |

## NotificationService
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Deliver app notifications (if selected or not invite sent, organizations broadcast<br>• Handle push notifications and in-apps alerts<br>• Create log entry of the notification | Lottery, EventDB, ProfileDB, Organizer, Participant, NotificationLog |

## NotificationLog
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Save a log of a notification action (who sent it, what type, which event) | NotificationService, Admin |

## Participant
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Browse/search/view events (through QR code)<br>• Join/leave waiting lists<br>• Accept/Decline invitation <br>• View waiting list size and status (receive notifications) | EventDB, WaitingList, NotificationService,ProfileDB, LotteryService |

## Lottery
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Do the primary draw of participants for an event<br>• Manage replacement draws<br>• Send notifications to the selected participants<br>• Add log to the notifications of when the draw happened and who drew it | EventDB, WaitingList, Organizer, AuthenticationManager, ProfileDB, NotificationService |

## QRCode
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Generate QR image for the event<br>• Scan and decode QR codes | EventDB, Organizer |

##USE THIS TEMPLATE PLEASE :)
## <Class Name>
| **Responsibilities** | **Collaborators** |
|------|---------|
| • <Responsibility 1><br>• <Responsibility 2><br>• <Responsibility 3> | <Collaborator A>, <Collaborator B>, <Collaborator C> |
