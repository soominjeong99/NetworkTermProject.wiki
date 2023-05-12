Represent the flow of the program with Event-driven modeling and Data-driven modeling

# Overall
![Overall](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/f7085bb7-a369-4078-ac5e-bb4a443bf43f)
1) User tries to log in from the login page.  
If there is no user information, the user need to register as a member. After the membership registration is successful, the user can log in.
2) Entering the main waiting page, the user waits on the waiting page until playing the game.
3) When the opponent accepts the game request, the game page opens and changes to game mode.
4) When the game is over, user will return to the waiting page, and you can exit by pressing the exit button.

# Sign up
![SignUp](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/18788238-49af-46b0-a287-30b530683302)
1) Enter user's information
2) The entered member information is saved to the server and a text file.
3) Membership registration is completed.

# Login
![Login](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/d4c70840-2ede-4990-b8d9-9dc140d8b572)
1) Enter your ID and password
2) Check if there is any saved member information
3) Successfully log in

# In Game
![Play](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/e718d1e5-8268-43c5-9c29-4e5d301db3a8)
1) 1:1 game mode starts when a waiting user requests a 1:1 game from another user or receives a request from another user and accepts the request.
2) When all players are ready for the game, the game begins.
3) After the win or loss of the game is decided, the user goes back to the main waiting page.

# Client-server Pattern
![architectureDesign](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/6f173e12-05e3-4586-a38e-4e08d253660c)
* The server, client server, and game server for game operation are organically combined with each other to proceed with the program.  
* When all servers are connected, the client creates a UI and displays the screen. 
* The server uses threads to manage the server. 
* If user clicks a button on the UI or enters content, the information is transmitted to the client network and appropriate action is taken. 
* Client network and personal server request and respond to each other data through protocol communication.