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


##USE THIS TEMPLATE PLEASE :)
## <Class Name>
| **Responsibilities** | **Collaborators** |
|------|---------|
| • <Responsibility 1><br>• <Responsibility 2><br>• <Responsibility 3> | <Collaborator A>, <Collaborator B>, <Collaborator C> |
