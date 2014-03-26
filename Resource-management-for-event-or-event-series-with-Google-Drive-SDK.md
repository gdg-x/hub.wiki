* Organizers should be able to add organizers to a drive folder by selecting an event tag.
* Organizers should be able to add speakers to a drive folder

### Event series
All organizers of a chapter that is hosting an event with the given tag are automatically added to the selected folder.

Steps:
1) text input for tag
2) pick drive folder (https://developers.google.com/picker/docs/)
3) get events with tags (https://hub.gdgx.io/api/v1/events/tag/:tagname)
4) for each event get chapter
5) for each chapter get organizers (Chapter.organizers)
6) for each organizer add permission (https://developers.google.com/drive/v2/reference/permissions/insert)
7) As a result list number of users that have permission of this folder an a link to the folder