Event API 

Unify the ability to create and manage events across Meetup, Dev Site

Seb: Fetch events from Dev Site 2 times a day at present
 - Request that you can synchronize lists between Google+ and Hub
 - Problem with G+ events is that there is no 
 - EventBrite, TechUp (Swiss), Nashville, Meetup, Google+ Events
 - Already signed in on Hub and Frisbee -- use other GDG[x] services afterwards (e.g., get count of attendees)

 Goal is to eliminate Meetup and Eventbrite and all other sources 
 - Hub pulls in data from Dev site, makes API available to allow 3rd party 
 - Migrate people slowly to using Hub API to provide ability to do consistent query and correlation across data


Workflow (Etienne)
  - Currently: 

 Hub API Feature Requests
  - Meetup integration = pull data from Hub and create event on Meetup. Then write adapter to pull data in  
    from meetup and update the Hub with results from the event post-completion.
  - Hub authenticates you are an organizer and allows you to update the data for your events
  - New workflow proposed: create event on dev site, go to Hub and "manage" event there. Write adapter (using Hub API) to push/pull event data from 3rd parties.

  - Base event model = date, time, location, chapter
  - Extended event model = tags, events, waitlist, check-in types (NFC/other), do you need additiona data from attendees(e.g., sending email to attendees)
  - Wiki page on GitHub (Event extension) --already exists
  - Automatic feedback forms (e.g., attendee surveys) 

  
Observations:
Members make to0do lists, thought about hangouts
Hangouts API is fairly limited. There may be supportto Hangouts - may switch to WebRTC later. But that would be advanced feature for event management - prepare events, handle events, feedback & reporting. 

Prepare Events
- Tags: custom tags can be supported via the Hub API but not available directly via the Dev site
- Tasks List: on the roadmap (for v2??) -- right now assuming 3rd party (e.g., Trello)
- Visualizations: yes, but (depends on time)

Handle Events
 - Check in (NFC, QR Code fall back, Manual organizer check-in)
 - Migrating to Hub requires attendees to have G+ accounts (what are the challenges)
 - Benefits vs. drawbacks (clear identity, hangouts, calendar)
 - How do you handle walk-ins? They can be counted as a person but there won't be automated counting.

Feedback & Reporting
 - Have a simple form editor - have a custom form attached to events for survey (to every checked in attendee)
 - RSVPs and checkins - get stats on no-show profiles
 - Gamification - reputation and achievements
 - Ratings & Reviews for speakers and event
 - Speakers identified - they can own their profile and update their own content