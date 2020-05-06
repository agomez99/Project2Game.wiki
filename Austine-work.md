my process:
I first created a HTML to hold canvas
Learned to write out mouse functions to draw out to canvas
Socket.IO connection were then added to enable real time, bi-directional communication between web clients and server.
Pseudo code the sockets to handle the game flow
Sockets were then created to handle the data from the mouse and canvas.
Next the sockets were created to handle players actions in the game

 A single player joining the game automatically becomes the drawer
 If another player joins they become a guesser 
 If the guesser answer correctly they become drawer and screen switches, other player becomes guesser
 *If one player leaves the remaining player becomes drawer.(bug players have to reload to continue play)
 *only see drawing when currently connected nothing before



