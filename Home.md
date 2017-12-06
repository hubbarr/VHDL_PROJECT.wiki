Welcome to the VHDL_PROJECT wiki!

Welcome to our 287 VHDL Design Project. The concept for our project is to create a maze game on an FPGA using VHDL. We came up with this concept by merging several different ideas that we had until we came up with one that was in scope with our knowledge and ability with VHDL. 

Our maze requires you to navigate a maze but it is not as simple as just finding the exit. The exit is blocked by a gate that is only unlocked by retrieving a key that is located at a different location in the maze. The game consists of three levels that get progressively harder to solve. 

Design 

The design of our project is built in two main components, we have a VGA block that initiates and runs the VGA component of the FPGA and we have a image generator block that allows us to draw to the screen through the FPGA. 

Explain your design - Include a top level block diagram
Separate hardware blocks into different sections (or pages)

Contributions

Our team consisted of three team members: Rick Hubbard, Austin Schaper and James Fischer. 

Each team member had various levels of coding ability and knowledge of VHDL but each contributed to the project in their own respective ways. 

The project was not broken into parts but we met every day in the lab and worked on every portion of this lab together. We were able to build off of each others knowledge of VHDL and other coding languages and this allowed us to solve complex problems that this project presented. 

Known Issues (if any)

Issues: There are no known issues at this time, we performed extensive debugging of our game.   
 
Possible Solutions: 

Intellectual Property

IP: What is your IP in all of your code? Highlight the code that you have written from scratch

The VGA component of the project is the only part of our project that was not created by our team. We found this package on eewiki as a tutorial into how to design and implement VGA on an FPGA. 

The website where this code can be found is : https://eewiki.net/pages/viewpage.action?pageId=15925278

Merits: This project was created in a community lab where many students were working on their own projects so questions and ideas were being bounced off of anyone and everyone. While we did not use anyone else's code or methods in general we would like to thank our classmates for helping to answer any questions we may have had.   

Conclusion

Overall this project proved to be a bit more difficult than we initially thought but it turned out we learned much more about VHDL than we thought we would. Some of the greatest challenges we faced involved setting up and initializing the VGA controller to work with the FPGA, getting objects to move on the screen and detecting on screen collisions. While these challenges seemed insurmountible at first we were able to do trial and error and rely on previous labs in able to accomplish our original task of creating a fully functional multi-level maze. 

Overall view of the project
References
Include any and all references to code you have used from online, and any links that you may have referenced through the project
