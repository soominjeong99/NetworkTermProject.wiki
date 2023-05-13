Implemented source code and UI
# Start game
![capture1](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/a36e20d6-ba02-4fea-adc0-bfce52437f12)
* To start the game, please run **the server, the game server for game operation, and the client server in order**. 
* When the server is started, it opens a socket, waits for a response from the client, and prints a message indicating that the server is connected. 
* When the game server is started, the game status changes to waiting. 
* When the client server is started, the server connection message is displayed and the client login screen is displayed.

# Server
![capture2](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/ecb8902d-77b8-4eb9-bc17-2e6e901dd3d6)
* **Threads are used to manage each user**
* **Open a socket to communicate with the client**
* When the Personal Server is created, the game state changes to waiting, which is a game available state.

# Sign Up
![capture3](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/a673442f-4018-4c3a-abec-2108c93d5216)
* In the case of a new user, login does not proceed because there is no information about the user.   
* The information received from the user is **ID, name, password, password confirmation, email, and SNS** information. 
* The entered ID is used as a nickname when playing the game.

## Password Encryption
![capture4](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/09ce668f-2a5b-4507-9cc4-b8ffd1b9ebf2)
* **Salt(random number value) is combined with the one-way SHA512 method**. 
> * In addition to a one-way hash function that maps original data by some mathematical operation and converts it into completely different encrypted data, encryption through a salting process in which a random string is appended to it  
> * If each user uses a different salt, even if the password is the same, the value of the data encrypted by the hash is different  
> * Used to enhance security
* The code on the right generates a random number through the salt function and encrypts it using the password entered by the user and the random number generated earlier. 
* In the userData text file that manages the user's information, you can see that the user's information and encrypted password are stored.

# Login
![capture5](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/032aba78-3375-4081-afbe-579019a38f60)
* **When user clicks the sign up button, the entered user information is saved to the server and text file.**
* Enter the ID and password, it checks if there is member information stored on the server  
* If not, an error message is displayed.

# Main Page
![capture6](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/199fb7bd-3deb-4e52-95c3-9f6fa99f98f0)
* It's the **entire waiting room** that appears after logging in   
* In the upper left corner, there is **a list of users logging in**
* Below that, it is configured so that you can **chat for exchanges between waiting users**. 
* On the right side, when creating a **game room**, the created game room information is displayed. 
* Users can create **regular game rooms and secret game rooms** that require a password to enter.
* **Synchronized game request-approval when requesting a game match**. After checking whether the user in the game room is ready to play, if the request is approved, it is converted to 1:1 game mode.

# Chatting
![capture7](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/190dd3b5-80c0-4dfc-a6d2-86d4fd975fd0)
* Chat between users
* **Whisper to other users or request a 1:1 match** by using commands stored in the program. 
* _If you are already in a match against another user or request a match from a user who is requesting a match, we have processed it so that no additional requests are made, and a pop-up message will be displayed._
* If the request is approved, it will be converted to 1:1 game mode. 
* **Messages entered in the chat room are exchanged between the server and the client through UDP socket communication.**

# Game
![capture8](https://github.com/soominjeong99/NetworkTermProject/assets/79966717/fe3a2429-0087-482e-bfb5-012b8ed574d9)
* Users participating in the game are classified by the **color of the discs** placed on the board
* Game can only be played by stacking them from the bottom according to the rules of the three-dimensional bingo game. 
* In 4-Bingo, the player who first creates a state in which four connected discs are connected in a row, column, or crosswise wins
* **Win or loss result is saved as a text file.**