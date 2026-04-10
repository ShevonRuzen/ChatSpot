# ChatSpot

ChatSpot is a full-stack chat application with a React Native frontend and a Java backend. The project is organized into separate `Frontend` and `Backend` folders so the mobile client and server can be developed and run independently.

## Project Overview

- `Frontend/ChatApp/ChatApp`: React Native app built with Expo, TypeScript, and Tailwind-style styling.
- `Backend/ChatApp/ChatApp`: Java web application using Servlets, Hibernate ORM, WebSocket support, and GlassFish deployment.
- The application supports real-time chat, user authentication, profile images, and message persistence.

## Key Features

- Real-time messaging using WebSockets
- User sign-in and profile handling
- Image selection and upload support from device gallery
- Persistent chat storage in MySQL database
- Clean frontend UI built with React Native and Expo
- Backend API and socket service in Java Servlet environment

## Tech Stack

- Frontend:
  - React Native
  - Expo
  - Expo Go
  - React Navigation
  - Expo Image Picker
  - TypeScript
  - Tailwind-style CSS with NativeWind

- Backend:
  - Java Servlets
  - Hibernate ORM
  - GlassFish application server
  - WebSocket API
  - MySQL database

- Development Utilities:
  - ngrok (optional) for secure tunneling during mobile testing

## Project Structure

```
ChatSpot_Frontend&Backend/
├── Backend/
│   └── ChatApp/
│       └── ChatApp/
│           ├── build.xml
│           ├── nbproject/
│           ├── src/
│           │   ├── java/
│           │   │   ├── controller/
│           │   │   ├── dto/
│           │   │   ├── entity/
│           │   │   ├── socket/
│           │   │   └── util/
│           │   └── conf/
│           └── web/
│               └── index.html
└── Frontend/
    └── ChatApp/
        └── ChatApp/
            ├── App.tsx
            ├── index.ts
            ├── package.json
            ├── tsconfig.json
            ├── babel.config.js
            ├── tailwind.config.js
            ├── global.css
            └── assets/
```

## Running the Frontend

1. Open `Frontend/ChatApp/ChatApp` in VS Code.
2. Install dependencies with `npm install` or `yarn install`.
3. Start the Expo development server with `npm start` or `expo start`.
4. Open the app on your device using Expo Go or an emulator.

## Running the Backend

1. Open `Backend/ChatApp/ChatApp` in NetBeans or IntelliJ IDEA.
2. Ensure the MySQL database is configured and accessible.
3. Build and deploy the Java web app to GlassFish.
4. Start the backend server and verify the WebSocket/API endpoints.

## Notes

- Use `ngrok` if you need to expose the backend to a mobile device outside your local network.
- The frontend is intended to run inside VS Code / Expo development environment.
- The backend is intended to be run from a Java IDE such as NetBeans or IntelliJ.
