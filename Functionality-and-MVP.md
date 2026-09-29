# Functionality and MVP

> This is the original MVP plan. Each item is marked with what shipped.

1. Heroku: **Shipped.** Hosted on Heroku until Heroku ended its free tier in November 2022.
2. User Auth - CRUD: **Shipped**, with a demo login
  * User will be able to log in
  * User will be able to log out
  * User will be able to sign up
3. Rooms - CRUD: **Shipped**
  * User will be able to create rooms
  * User can invite other users to their rooms (by sharing the room's link)
  * User will be able to join rooms
  * User will be able to leave rooms
  * User will be able to delete rooms
  * User will have solo room (created automatically at sign up)
4. Problems - CRUD: **Shipped**
  * Rooms will contain list of problems (75 default problems)
  * Problems can be checked for completion
  * Problems can be unchecked
  * Each problem will contain a code editor (JavaScript, with autosave and a Run button that checks the code against a test case)
  * Users can create their own problems (and edit and delete them)
5. Websocket: **Shipped**
  * Users will be able to text with other users in the same room
  * Users can work on same code editor together
6. Progress Tracker: **Shipped**
  * Users will have a progress tracker (one per room, shared by the room's members)
  * Progress tracker will update as user completes problems
7. Production README: **Shipped**
