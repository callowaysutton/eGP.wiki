# Welcome to the eGP wiki!

## What to do?
eGP starts out in the Morphic Interface. Right clicking in the environment provides you with a drop down menu that allows you to do many things. For now, since we are just going to make a simple project, click on the option that says "enter project editor."
Now you should see a screen with 4 panels; the stage being on the top right, the classes/instances panel in the bottom right, plus the script editor and block palette on the right side.

## How to start a new Project
To make a new project click the button at the top that says "new" and if a confirmation box comes up asking about discarding the current project, click "yes" and continue. After this, save the project and name it whatever you like at some location on your computer.

## Example project
In this example project, we're just going to write "Hello world!" into the eGP console.
First, what you are going to want to do is get a
```
When I Receive [go]
```
hat block and place it into the block editor (the bottom left panel). Then you are going to want and either search for or go to the 'Debugging' category in the Block Palette and get the
```
console print [Testing 1, 2, 3]
```
block. Place this under the
```
When I Receive [go]
```
block and then retype the input for the console print block to "Hello World!".

Congratulations, you just made your first (maybe?) eGP project.
Now, how do you compile it?

## Compiling eGP Projects
To compile a project click on the "Export as App" button in the top left hand corner of the screen and find a destination for the binary file that will be produced.


**eGP creates binaries that are based from the operating system you are currently using, so making binaries for other systems requires you to either use emulation or another machine.