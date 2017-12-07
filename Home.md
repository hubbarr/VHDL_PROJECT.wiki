Welcome to the VHDL_PROJECT wiki!

Welcome to our 287 VHDL Design Project. The concept for our project is to create a maze game on an FPGA using VHDL. We came up with this concept by merging several different ideas that we had until we came up with one that was in scope with our knowledge and ability with VHDL. 

Our maze requires you to navigate a maze but it is not as simple as just finding the exit. The exit is blocked by a gate that is only unlocked by retrieving a key that is located at a different location in the maze. The game consists of three levels that get progressively harder to solve. 

Design 

The design of our project is built in three main components, we have a VGA block that initiates and runs the VGA component of the FPGA and we have a image generator block that allows us to draw to the screen through the FPGA and there is also our entity block which is where we wrote all of our code for the program. The entity block consists of all the inputs and outputs of the system necessary for our project to work. The entity block originally came with the VGA files but we had to change it to accommodate the extra inputs and outputs necessary for our code to work. This entity block is where we tie in the keyboard to the main program. 

Our final block diagram looks as follows: 

![](https://github.com/hubbarr/VHDL_PROJECT/blob/master/block.jpg?raw=true)

The first maze our program creates looks like this: 

![](https://github.com/hubbarr/VHDL_PROJECT/blob/master/image%20(1).jpeg)

This maze requires you to get a key that is in the top right part of the maze to open the barrier gate blocking the exit. Once you have successfully retrieved the key and navigated to the goal you are automatically transferred to the next level which looks like this: 

![](https://github.com/hubbarr/VHDL_PROJECT/blob/master/image.jpeg)

We wanted to incorporate a finish page and we completed and documented the code for it but time ran out before we were able to get it working without any bugs. The way the code is written it is easy to add new mazes, the program can hold up to 30 mazes or more if you change the vector setting of the room counter that initializes which maze you are playing. 

Contributions

Our team consisted of three team members: Rick Hubbard, Austin Schaper and James Fischer. 

Each team member had various levels of coding ability and knowledge of VHDL but each contributed to the project in their own respective ways. 

The project was not broken into parts but we met every day in the lab and worked on every portion of this lab together. We were able to build off of each others knowledge of VHDL and other coding languages and this allowed us to solve complex problems that this project presented. 

Known Issues (if any)

Issues: There are a few issues that exist within the game itself, but it was difficult to debug these issues as they were not consistent issues. The conclusion that we came too was that the board was having a hard time deciphering some of our code in regards to collision detection and caused the game character to glitch and jump to different spots on the board.  
 
Possible Solutions: A solution would be to go back through and fully optimize the code. We instituted a temporary fix which if the game glitched the character was reset to its last known position. This fix seems to have smoothed out game play and eliminated most of the glitches in the game. 

Intellectual Property

Our program consisted of over 1,000 lines of code including the components needed to run the VGA and keyboard. We hand wrote nearly 750 lines of code creating the mazes, creating the character, allowing the character to move, collision detection with the walls, changing rooms upon completion and many more things. The code that we borrowed is well documented within the project itself with the original copyrights still in tact but we have also documented it below. 

The VGA component of the project of our project was not created by our team. We found this package on eewiki as a tutorial into how to design and implement VGA on an FPGA. 

The website where this code can be found is : https://eewiki.net/pages/viewpage.action?pageId=15925278

The keyboard interface and debouncer program came from eewiki as well, these provided the necessary files and processes in order to implement a keyboard into our project. 

The website where this code can be found is : https://eewiki.net/pages/viewpage.action?pageId=28278929

Merits: 
Thanks to the group of Kevin Rapsard, Aaron Brown and Christopher Karam for helping us to incorporate the keyboard as a peripheral in our project. 

Conclusion

Overall this project proved to be a bit more difficult than we initially thought but it turned out we learned much more about VHDL than we thought we would. Some of the greatest challenges we faced involved setting up and initializing the VGA controller to work with the FPGA, getting objects to move on the screen and detecting on screen collisions. While these challenges seemed insurmountable at first we were able to do trial and error and rely on previous labs in able to accomplish our original task of creating a fully functional multi-level maze. 

