{DRAFT}
# Attributes
* Zero configuration needed (after default chapter setup)
* Automatic notifications about upcoming events (opt-in) and reminders to registered events
* Automatic post event survey about satisfaction and feedback
* Waiting list prioritization based on points (+ for attended event, - for no shows, ...)
** This prioritization only applies if event is fully booked and event is configured that you can sign up until a deadline and only after that tickets will be given out
** This could be used in events where you know it will exceed your capacity (room or budget)
 
# Menu
## User
A user who is logged in shall have a menu point RSVPs to see all of his past and future RSVPs with the ability to cancel a future RSVP

## Lead
A lead shall have a manage RSVPs point where he can set the default settings for his chapter and customize the settings for each event from his chapter.

# User stories
* As a lead, I want to know how many pizza I have to order.
* As a lead, I have to hand over a list of registered users to the security.
* As a lead, I want to raffle a swag to the users that currently attend the event.
* As a lead, I want to share the presentations of the event with the community.
* As a lead, I want to thank the speakers after the event.
* As a lead, I have to update the statistics at developer.google.com after the event.

* As a user, I want to get a confirmation when I am registered for an event.
* As a user, I want to get informed when my registration changes its state (from waiting -> confirmed)
* As a user, I want to get a notification about an event two days before the event.
* As a user, I want to send a message to all users that attended the event (during or after the event).
* As a user, I want to recognized veterans of the group.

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
Leads can contact through hub which send a mail in the name of the logged in lead.
* Name (handle)
* Full Name (required if conf set)
* E-Mail (for reminder, post survey and raffles)
* T-Shirt size (optional)
* Main GDG (optional)