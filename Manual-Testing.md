## Game:

1)Start application.py with "python3 application.py" in the Linux command terminal.

2)Login with User3 in a normal tab and login with User4 in a private tab.

3)Type in the text box /start/ to start the game, a chess board should be printed out.

4)Before switching the user wright /e4/ twice, the first time a pawn is going to move on
the board and the second time a "Not your turn" message will pop up.

5)Try /draw/ and switch the user(tab) to accept it with /draw/, a "draw accepted" message should be printed. 

6)Run the following moves switching users(tabs) after every move:
/e4/, /e5/, /Qh5/, /Nc6/, /Bc4/, /Nf6/, /Qxf7/
A message will pop up saying the first player won(the one starting with /e4/).

7)Restart the game with /start/ to be sure that the board has been cleaned after the last game.

## Web:

1)Try logging in with a dummy account using wrong password and/or username.

2)Login and check the lobby room.

3)Edit account by going to /edit page, check db for changes in user data.

4)Switch rooms by clicking on other user names, a text saying you joined "User4(*me*) has joined user3(*other users*) room".

5)Test register fail casses by giving the following input options:
-long/short username, long/short password;
-viable username and password.
After making the new account check the db to make sure the user has been added.