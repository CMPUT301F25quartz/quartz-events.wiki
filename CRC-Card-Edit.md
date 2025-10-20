# CRC Cards

> One-file, GitHub-ready CRC cards for the Event Lottery app.  
> Format: **H2 class name**, responsibilities as bullets, collaborators comma-separated.  
> Includes Activities, Controllers, DB/Connectors, Services, Models, and **ListAdapters**.

---

## User
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • View event lists<br>• Manage their own profile | AuthenticationManager, NotificationService, ProfileDB |

## Organizer
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Create/edit/publish events (set registration window & capacity)<br>• Generate event QR code<br>• Manage waiting list and replacements<br>• Run lottery draws and replacement draws<br>• Send announcements to waiting/cancelled/selected groups<br>• Export attendance list | EventDB, QRCode, NotificationService, Lottery, WaitingList, EventController |

## Admin
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Browse events/profiles<br>• Moderate/remove events, images, profiles, organizers<br>• Review notification logs & app policy compliance | EventDB, ProfileDB, NotificationLog, AuthenticationManager, AdminController |

## Participant
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Browse/search/view events (incl. via QR)<br>• Join/leave waiting lists<br>• Accept/decline invitations<br>• View waiting list size and status; receive notifications | EventDB, WaitingList, NotificationService, ProfileDB, LotteryService |

---

## Profile
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Store user identity & contact info<br>• Store preferences & roles (organizer/admin/participant)<br>• Update personal information | AuthenticationManager, ProfileDB |

## Event
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Hold event info (title, description, location, date/time, poster)<br>• Maintain capacity/status (Open/Full/Closed)<br>• Track participants & registration window | EventDB, WaitingList, Organizer |

## EventList
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • In-memory collection of Events for browsing/searching<br>• Provide filtered/sorted subsets (status/category/date)<br>• Expose list state for adapters | EventDB, Event, EventListAdapter |

## WaitingList
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Add/remove participants for an event<br>• Track size, capacity, and registration window<br>• Provide selection pools to Lottery | Event, EventDB, Lottery, Organizer, Participant |

---

## AuthenticationManager
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Handle sign-up/sign-in/sign-out<br>• Issue auth tokens / validate roles<br>• Create default Profile on first login | ProfileDB, User, EventDB |

## NotificationService
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Deliver push & in-app notifications (selected/not selected/announcements)<br>• Template & schedule messages per audience<br>• Persist notification outcomes | Lottery, EventDB, ProfileDB, Organizer, Participant, NotificationLog |

## NotificationLog
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Persist who/what/when notifications were sent<br>• Provide audit/history queries for Admin | NotificationService, Admin, NotificationLogDB |

## Lottery
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Run primary & replacement draws based on rules<br>• Produce selected & waitlisted sets deterministically (seeded) or randomly<br>• Trigger notifications to selected/cancelled cohorts | EventDB, WaitingList, Organizer, AuthenticationManager, ProfileDB, NotificationService |

## QRCode
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Generate QR images for event access/links<br>• Scan & decode QR payload (deep link) | EventDB, Organizer, EventActivity |

---

## EventController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Create/update/delete events; validate inputs<br>• Orchestrate publish/unpublish & status transitions<br>• Coordinate sorting/filtering & paging for lists | EventDB, EventList, Event, EventListActivity, Organizer |

## ProfileController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Create/update/delete profiles; validate fields<br>• Role assignment & permission checks<br>• Provide profile data to activities | ProfileDB, AuthenticationManager, ProfileActivity |

## AdminController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Moderate/remove events/profiles/images<br>• Review NotificationLog and export audits<br>• Enforce policy actions | EventDB, ProfileDB, NotificationLog, AdminActivity |

## WaitingListController
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Join/leave logic with window/capacity checks<br>• Expose waiting-list metrics for UI<br>• Invoke Lottery replacement draws when needed | WaitingList, EventDB, Lottery, WaitingListActivity |

## LotteryService
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Encapsulate draw algorithms & fairness checks<br>• Replay/seed control and auditability<br>• Return selection results for persistence | Lottery, EventDB, NotificationService, WaitingList |

---

## EventDB
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Persist events (CRUD) in Firestore<br>• Query by filters/sorts (title/date/status/category)<br>• Manage subcollections (participants, posters) | EventDBConnector, Event, EventController |

## ProfileDB
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Persist profiles (CRUD) in Firestore<br>• Query by role/contact identifiers<br>• Link auth UID ↔ profile | AuthenticationManager, Profile, ProfileController, ProfileDBConnector |

## NotificationLogDB
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Store notification log records (sender, audience, event, timestamp)<br>• Provide export & query endpoints | NotificationService, AdminController, NotificationLogDBConnector |

## EventDBConnector
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Low-level Firestore connectivity for events<br>• Handle network/retry/offline caching | EventDB |

## ProfileDBConnector
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Low-level Firestore connectivity for profiles<br>• Handle network/retry/offline caching | ProfileDB |

## NotificationLogDBConnector
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Low-level Firestore connectivity for notification logs | NotificationLogDB |

---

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

## WaitingListActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Show waiting list membership & position<br>• Accept/decline invitation UI<br>• Organizer tools: replacement draw, announcements | WaitingList, WaitingListController, LotteryService, NotificationService, WaitingListAdapter |

## ProfileActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Show profile details & role badges<br>• Edit contact info/preferences<br>• Show notification settings | Profile, ProfileController, NotificationService |

## AdminActivity
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Admin console for browsing moderation queues<br>• Remove events/profiles/images<br>• View/Export notification logs | AdminController, EventDB, ProfileDB, NotificationLogDB, NotificationLogAdapter |

---

## EventListAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind Event data to list cells/cards<br>• Render state variants (Open / Full / Closed / Selected / Not Selected)<br>• Emit click callbacks for navigation | Event, EventList, EventListActivity |

## WaitingListAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind participant entries and positions<br>• Show invitation statuses & actions<br>• Support sorting/filtering by status | WaitingList, WaitingListActivity |

## ProfileListAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind profile entries for admin/organizer views<br>• Show roles, contact info, flags<br>• Provide selection callbacks (moderation/edit) | Profile, AdminActivity, ProfileActivity |

## NotificationLogAdapter
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Bind notification log rows (time, audience, type, event)<br>• Provide filters by event/sender/type<br>• Support export selection UI | NotificationLog, AdminActivity |

---

## PosterUploader
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Pick/crop/compress poster images<br>• Upload to storage and return URL<br>• Validate MIME/size constraints | EventEditActivity, EventController |

## SearchBar / Filters (UI Components)
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Capture queries & filter selections<br>• Notify controller to re-query/re-sort<br>• Persist last-used preferences | EventListActivity, EventController, EventListAdapter |

---

## Validation
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Reusable validators (dates, capacity, roles, windows)<br>• Provide error messages per field<br>• Prevent invalid state transitions | EventController, ProfileController, WaitingListController, EventEditActivity |

## Permissions
| **Responsibilities** | **Collaborators** |
|------|--------------|
| • Centralize role/permission checks<br>• Guard admin/organizer actions in UI & controller layers | AuthenticationManager, AdminController, EventController |

---
