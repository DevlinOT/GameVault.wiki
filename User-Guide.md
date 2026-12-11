# GameVault – User Guide

## 1. Getting Started

GameVault requires Node.js and access to a MongoDB Atlas database.

### Starting the Frontend

Open a terminal in the main GameVault project folder.

Run `npm install` to install the required dependencies.

Run `npm run dev` to start the frontend.

Open http://localhost:5173/ in a web browser.

### Starting the Backend

Open a second terminal and navigate to the BackEnd folder.

Run `npm install` to install the backend dependencies.

Create a `.env` file containing the MONGODB_URI variable with a valid MongoDB Atlas connection string.

Ensure that your current IP address is permitted in MongoDB Atlas.

Run `node server.cjs` to start the backend.

Both the frontend and backend must remain running while using the application.

## 2. Home Page

The home page introduces GameVault. The navigation bar allows users to access the library, add games and view statistics.

## 3. Adding a Game

Select Add Game from the navigation bar.

Enter the following information:

- Game name
- Platform
- Genre
- Cover image URL (optional)
- Completion status
- Rating
- Hours played

Click Add Game to save the information to the database. The application will return to the library page.

A rating of zero represents an unrated game for the purposes of collection statistics.

## 4. Viewing the Library

Select My Library from the navigation bar.

All games stored in the database are displayed as individual cards containing their information.

## 5. Searching and Filtering

Use the search bar to find games by name.

The platform and status dropdown menus allow users to narrow down the displayed collection.

Games can also be sorted by highest rating, most hours played or alphabetical order.

## 6. Editing a Game

Locate the game you wish to update and select Edit Game.

The existing game information will automatically populate the editing form.

Make the required changes and select Save Changes.

## 7. Deleting a Game

Select Delete Game on the relevant game card.

A confirmation message will appear. Confirm the deletion to permanently remove the game from the database, or select Cancel to keep it.

The library will automatically refresh after a successful deletion.

## 8. Viewing Statistics

Select Statistics from the navigation bar.

This page displays:

- Total games
- Completed games
- Currently playing games
- Backlog games
- Total hours played
- Average rating
- Collection completion percentage

## 9. Random Game Picker

On the Statistics page, select Pick a Random Game.

GameVault will randomly choose a game from the user's backlog and display its information.

If the backlog is empty, the application will display a notification.

## 10. Troubleshooting

If games are not appearing, ensure that the backend server is running on port 4000 and is successfully connected to MongoDB Atlas.

If the website is unavailable, ensure that the Vite frontend is running.

If MongoDB cannot connect, check the database credentials and IP Access List.