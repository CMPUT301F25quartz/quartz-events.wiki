# User
## User
|**Responsibilities**  | **Collaborators** |
|------|---------|
|  • View event lists<br>• Manage their own profile | AuthenticationManager, NotificationService, ProfileDB |

# Organizer
## Organizer
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Create/edit/publish events (establish registration window & capacity)<br>• Generate the QR code<br>• Manage the waiting list <br>• Generate the QR code <br>• Run the draw (run the lottery, manage replacements) <br>• Send announcements to waiting list/canceled/selected groups <br>• Export attendance list | EventDB, EventController, QRCode, NotificationService, Lottery, WaitingList |



# Admin
## Admin
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Browse the events/profiles<br>• Moderate/remove events, images, profiles and organizers <br>• Adhere to app policies | EventDB, ProfileDB, NotificationLog, Authentication, AdminController |

## AdminActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Admin console for browsing moderation queues<br>• Remove events/profiles/images<br>• View/Export notification logs | AdminController, EventDB, ProfileDB, NotificationLogDB, NotificationLogAdapter |

## AdminController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Moderate/remove events/profiles/images<br>• Review NotificationLog and export audits<br>• Enforce policy actions | EventDB, ProfileDB, NotificationLog, AdminActivity |



# Participant
## Participant
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Browse/search/view events (through QR code)<br>• Join/leave waiting lists<br>• Accept/Decline invitation <br>• View waiting list size and status (receive notifications) | EventDB, WaitingList, NotificationService,ProfileDB, LotteryService |



# Profile
## Profile
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Holds the user's identity and contact info<br>• Store the user's preferences<br>• Update the person's information <br>• Shows the user's role (organizer, admin, participant) | AuthenticationService, User (Participant, Admin, Organizer), NotificationService, ProfileDB |

## ProfileDB
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Create/store user id<br>• Update the user information<br>• Delete user profile | AuthenticationManager, Participant, Admin, Organizer, Profile, ProfileDBConnector, ProfileConnector |

## ProfileController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Create/update/delete profiles; validate fields<br>• Role assignment & permission checks<br>• Provide profile data to activities | ProfileDB, AuthenticationManager, ProfileActivity |

## ProfileDBConnector
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Low-level Firestore connectivity for profiles<br>• Handle network/retry/offline caching | ProfileDB |

## ProfileActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Show profile details & role badges<br>• Edit contact info/preferences<br>• Show notification settings | Profile, ProfileController, NotificationService |

## ProfileListAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind profile entries for admin/organizer views<br>• Show roles, contact info, flags<br>• Provide selection callbacks (moderation/edit) | Profile, AdminActivity, ProfileActivity |



# Event
## Event
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Hold info about event(location, title, date, description, poster)<br>• Show event status (show capacity, if open/close)<br>• Track participants | WaitingList, EventList, EventDB, Organizer |

## EventList
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Filter the events for entrants<br>• Show the list of events<br>• Store events in DB | EventDB, Event, EventListAdapter |

## EventDB
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Manage information/subcollection for an event (id, event, info)<br>• Store all the events and their status | Event, AuthenticationManager, EventList, EventDBConnector, EventController |

## EventController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Create/update/delete events; validate inputs<br>• Orchestrate publish/unpublish & status transitions<br>• Coordinate sorting/filtering & paging for lists | EventDB, EventList, Event, EventListActivity, Organizer |

## EventDBConnector
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Low-level Firestore connectivity for events<br>• Handle network/retry/offline caching | EventDB |

## EventActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Display event details (title, description, poster, status, capacity, date/time, location)<br>• Join/leave waiting list actions<br>• Navigate to EventEditActivity (organizer) | Event, WaitingList, EventController, WaitingListController |

## EventEditActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Edit event fields; validate inputs (dates/capacity/status)<br>• Upload/update poster image<br>• Save/discard changes | Event, EventController, EventDB |

## EventListActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Display scrollable/browsable list of events<br>• Search/sort/filter (status/category/date)<br>• Navigate to EventActivity on selection | EventList, EventListAdapter, EventController |

## EventListAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind Event data to list cells/cards<br>• Render state variants (Open / Full / Closed / Selected / Not Selected)<br>• Emit click callbacks for navigation | Event, EventList, EventListActivity |



# Waiting List
## WaitingList
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Add or remove participants<br>• Show the current count/capacity using registration window | Event, EventDB, Lottery, Organizer, Participant |

## WaitingListController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Join/leave logic with window/capacity checks<br>• Expose waiting-list metrics for UI<br>• Invoke Lottery replacement draws when needed | WaitingList, EventDB, Lottery, WaitingListActivity |

## WaitingListActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Show waiting list membership & position<br>• Accept/decline invitation UI<br>• Organizer tools: replacement draw, announcements | WaitingList, WaitingListController, LotteryService, NotificationService, WaitingListAdapter |

## WaitingListAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind participant entries and positions<br>• Show invitation statuses & actions<br>• Support sorting/filtering by status | WaitingList, WaitingListActivity |


# Authentication
## AuthenticationManager
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Manage user login and sign up<br>• Create a default user profile (on first login)<br>• Handle sign out<br>• Validate roles (being an organizer, participant, admin) | ProfileDB, User, EventDB |



# Notification
## NotificationService
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Deliver app notifications (if selected or not invite sent, organizations broadcast<br>• Handle push notifications and in-apps alerts<br>• Create log entry of the notification | Lottery, EventDB, ProfileDB, Organizer, Participant, NotificationLog |

## NotificationLog
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Save a log of a notification action (who sent it, what type, which event)<br>• Provide audit/history queries for Admin | NotificationService, Admin, NotificationLogDB |

## NotificationLogDB
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Store notification log records (sender, audience, event, timestamp)<br>• Provide export & query endpoints | NotificationService, AdminController, NotificationLogDBConnector |

## NotificationLogDBConnector
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Low-level Firestore connectivity for notification logs | NotificationLogDB |

## NotificationLogAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind notification log rows (time, audience, type, event)<br>• Provide filters by event/sender/type<br>• Support export selection UI | NotificationLog, AdminActivity |



# Lottery
## Lottery
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Do the primary draw of participants for an event<br>• Manage replacement draws<br>• Send notifications to the selected participants<br>• Add log to the notifications of when the draw happened and who drew it | EventDB, WaitingList, Organizer, AuthenticationManager, ProfileDB, NotificationService |

## LotteryService
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Encapsulate draw algorithms & fairness checks<br>• Replay/seed control and auditability<br>• Return selection results for persistence | Lottery, EventDB, NotificationService, WaitingList |


# QRCode
## QRCode
| **Responsibilities** | **Collaborators** |
|------|---------|
| • Generate QR image for the event<br>• Scan and decode QR codes | EventDB, Organizer, EventActivity |


# Poster
## PosterUploader
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Pick/crop/compress poster images<br>• Upload to storage and return URL<br>• Validate MIME/size constraints | EventEditActivity, EventController |

# UI Components & Services
## SearchBar / Filters (UI Components)
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Capture queries & filter selections<br>• Notify controller to re-query/re-sort<br>• Persist last-used preferences | EventListActivity, EventController, EventListAdapter |


# Validation Service
## Validation
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Reusable validators (dates, capacity, roles, windows)<br>• Provide error messages per field<br>• Prevent invalid state transitions | EventController, ProfileController, WaitingListController, EventEditActivity |


# Access Control
## Permissions
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Centralize role/permission checks<br>• Guard admin/organizer actions in UI & controller layers | AuthenticationManager, AdminController, EventController |


##USE THIS TEMPLATE PLEASE :)
## <Class Name>
| **Responsibilities** | **Collaborators** |
|------|---------|
| • <Responsibility 1><br>• <Responsibility 2><br>• <Responsibility 3> | <Collaborator A>, <Collaborator B>, <Collaborator C> |
