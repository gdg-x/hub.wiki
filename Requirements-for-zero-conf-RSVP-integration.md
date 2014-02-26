{DRAFT}
# Attributes
* Zero configuration needed (after default chapter setup)
* Automatic notifications about upcoming events (opt-in) and reminders to registered events
* Automatic post event survey about satisfaction and feedback
* Waiting list prioritization based on points (+ for attended event, - for no shows, ...)
** This prioritization only applies if event is fully booked and event is configured that you can sign up until a deadline and only after that tickets will be given out
*** This could be used in events where you know it will exceed your capacity (room or budget)
 
# Menu
## User
A user who is logged in shall have a menu point RSVPs to see all of his past and future RSVPs with the ability to cancel a future RSVP

## Lead
A lead shall have a manage RSVPs point where he can set the default settings for his chapter and customize the settings for each event from his chapter.

# User stories

# Configuration options
* Max. attendees <int>
* Full name needed <bool> 
** (needed for example by google security for events in google buildings)
* Waiting list <int>
** 0 means no waiting list
* post event survey delay <int>
** Days after the event when the post survey will be sent
* post survey <form>
** Maybe a spreadsheet form link
*** Template form could be generated and then edited as usual by the lead
* open registration deadline <int>
** days prior the event when the registration opens
** if 0, registration opens immediately
** if set, only waiting list available until the registration opens
** on deadline users will get a mail to confirm that they are attending (if they get a spot)

# Registration fields
Those are saved to the logged in user account, email is handled confidential and not exposed to leads.
Leads can contact trough hub which send a mail in the name of the logged in lead.
* Name (handle)
* Full Name (required if conf set)
* E-Mail (for reminder, post survey and raffles)
* T-Shirt size (optional)
* Main GDG (optional)