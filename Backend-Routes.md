# Backend Routes
## GET /api/players/id
* query for a single player in the database, return all notes, evaluations, and media for the given player
## POST /api/players
* create a player instance of the players table
## POST /api/players/id/pitcher
* create a players pitcher evaluation instance
## POST /api/players/id/nonpitcher
* create a players nonpitcher evaluation instance
## POST /api/players/id/notes
* create a note instance of the notes table for a given player
## POST /api/players/id/images
* create an instance in the images table to hold the players coverphoto

# Components
* ###  Login, sign up
* ### Dashboard
* ### Player Form
* ### Evaluation Form
* ### Notes Form
* ### Search Page
* ### Player Profile Page
* ### Media upload page