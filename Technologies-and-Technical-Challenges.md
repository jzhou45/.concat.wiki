## Technologies and Technical Challenges

**Frontend:** React, Redux, React Router, Monaco Editor, Socket.io client, Axios
- React renders the pages and components, and React Router handles navigation between them.
- Redux stores the app's data, such as the current user, rooms, problems, and saved code.
- Monaco Editor, the editor behind VS Code, is the code editor for every problem.
- Axios sends requests from the browser to the backend API.

**Backend:** Node.js, Express, MongoDB with Mongoose, Socket.io
- Express provides the REST API for users, rooms, problems, and documents (saved code), and serves the React app in production.
- MongoDB stores the app's data, and Mongoose defines the models.
- [Socket.io](https://socket.io/) relays chat messages and code edits between users in real time.

**Authentication:** Passport with JSON Web Tokens, and bcrypt for hashing passwords.

**Technical Challenges:**

These were the challenges identified at the start of the project:
- Ensure Monaco Editor is functional and easily edited by multiple users at once.
- Ensure Socket.io is functional to provide real-time chats with audio and video streaming.

How they turned out:
- **Shared editor:** shipped. Edits are sent to everyone in the room through Socket.io, and the code saves automatically two seconds after an edit, showing who made the last change.
- **Real-time chat:** text chat shipped, with join and leave messages and saved history. Audio and video streaming were not built.
