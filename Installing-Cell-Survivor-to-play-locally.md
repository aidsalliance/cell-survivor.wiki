These instructions explain how to install the game locally on a PC or Mac. You will need an Internet connection for the initial setup, but after that you will be able to play the game while disconnected from the Internet.




A. Installing Cell Survivor to play on a PC
=========================================== 

1. Download the game by clicking [this link.](https://github.com/aidsalliance/cell-survivor/archive/gh-pages.zip) It’s about 2Mb, so it may take a minute or two on a slow Internet connection.

2. After the download has completed, locate the ZIP file ‘cell-survivor-gh-pages.zip’ which you have just downloaded.

3. Double-click the ZIP file to open it, and drag the ‘cell-survivor-gh-pages’ folder from the compressed folder to a new location. Drag the original ZIP file to the Recycle Bin, where you can delete it later.

4. Double-click the file ‘index.html’ in the top level of the uncompressed ‘cell-survivor-gh-pages’ folder. This should open a new window in your default web browser.

5. Play the game! You will be able to play Cell Survivor on your PC even when it’s not connected to the Internet.




B. Installing Cell Survivor to play on a Mac
============================================

1. Download the game by clicking [this link.](https://github.com/aidsalliance/cell-survivor/archive/gh-pages.zip) It’s about 2Mb, so it may take a minute or two on a slow Internet connection.

2. After the download has completed, locate the ZIP file ‘cell-survivor-gh-pages.zip’ which you have just downloaded.

3. Double-click the ZIP file to unzip it, and drag the ‘cell-survivor-gh-pages’ folder to a new location. Drag the original ZIP file to the Trash, where you can delete it later.

4. Double-click the file ‘index.html’ in the top level of the uncompressed ‘cell-survivor-gh-pages’ folder. This should open a new window in your default web browser.

5. Play the game! You will be able to play Cell Survivor on your Mac even when it’s not connected to the Internet.





C. Tinkering with Cell Survivor: Installing the development environment
=======================================================================

If you would like to learn how Cell Survivor works, or change the way it works, or learn how to create your own computer game, then follow the intructions below. You will need to install ‘Sublime Text 2’ (which is free to try), and some other development tools (all are free to use), so you will need administrator access to your computer. You will also need a good Internet connection to complete these steps, but after that you will be able to modify your copy of the Cell Survivor game without needing an Internet connection.




1. Install Sublime Text 2
-------------------------

Visit the [Sublime Text 2 downoad page](http://www.sublimetext.com/2) and follow the instructions to download ‘Sublime Text 2’ on your PC or Mac.




2. Install node and npm
-----------------------

Visit the [Node.js download page](http://nodejs.org/download/) and follow the instructions to download Node on your PC or Mac.




3. Install Git
-----------------------

Visit the [Git download page](http://git-scm.com/downloads) and follow the instructions to download Node on your PC or Mac.




4. Make a folder to contain Cell Survivor
-----------------------------------------

Open you computer’s terminal. On a PC this is ‘Command Prompt’ in the ‘Accessories’ option of the ‘All Programs’ menu. On a Mac, this is ‘Terminal’ in the ‘Utilities’ folder inside the ‘Applications’ folder.

When the terminal is ready, you should see the 'prompt' character, which is usually a dollar sign followed by a blinking cursor. Type this text after the dollar sign, and hit the 'return' key:  
`mkdir ~/cell-survivor`  
...which will create a new folder in your home folder. Now type:  
`cd ~/cell-survivor`  




5. Download the Cell Survivor files from GitHub
-----------------------------------------------

This may take up to ten minutes if you have a slow Internet connection.  
`$ git clone https://github.com/aidsalliance/cell-survivor.git`  
...after the download has completed, move into the repo folder be retyping:  
`cd ~/cell-survivor`  



6. Install developer dependencies from NPM
------------------------------------------

This may take up to three hours if you have a slow Internet connection.  
`$ npm install`




7. Install Gulp
---------------

Visit [Gulp’s Getting Started guide](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md) and follow the instructions to install Gulp.




8. Start tinkering!
-------------------

That’s it! You have everything you need to run a development environment for Cell Survivor.




