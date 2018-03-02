Welcome to the rotifera wiki!

With this tutorial, you will be allowed to completely use the rotifera drone with all the possibility it allows. 

# Implementation

If you are on Windows, it could be a good idea to download Source Tree, to have an intuitive git interface and to easily recover the new versions of rotifera. Then you sould donwload/clone the project rotifera into one of the computer's repository.

Connect first the computer on the buggy to his two 7.4V battery. Make sur that the battery have been fully charged. Then switch on the computer.

To access the computer, launch a terminal (putty for example on windows). Then connect on : nuc@134.157.180.105   [mdp:nuc]
You need to connect the computer to the lab network before. At the end, the programme embeded will be automatically launch when the computer switch on.

To launch the program, to need to write in the terminal : 

cd /home/nuc/rotifera/buggy/arbiter/build
./Release/arbiter &   [will make the program run in background task]

Then the program on the computer is launch and will allow to receive communication. To allow wireless communication, you need to launch the python program. To do so, write in the terminal:

cd /home/nuc/projects
python virtualRadioController.py

You can now receive information from the base machine.

Then you need to go in your computer's rotifera repository and launch with python in project\base the virtualRadioController

People need to install curses : http://www.lfd.uci.edu/~gohlke/pythonlibs/
///
Install wheel package. If you need more info about wheel click here.
Go to this repository.
Download a package with your python version, in example for python 3.4:
curses-2.2-cp34-none-win_amd64.whl
Install it (this command if for windows, in GNU/Linux install like other package)
python -m pip install curses-2.2-cp34-none-win32.whl
Just include in your python script:
import curses 
///

Above motors of the buggy you will find two wires orange and white pack together. You should connect the orange wire to the pin 22 and the white one to the pin 24 of the arduino. 

Then Enjoy !!!

# Creating your own application

In order to create your application, you need to create two python files. One will stand in the nuc of the buggy (in the repertory "project" and the other in your own computer. Those two python program will allow the conversation of the input of your system (board, eye tracker, head tracker etc...) to the actuator on the buggy(speed, position of the wheel) . Lets have a look into the different function available:

##On the Base



##On the Buggy

---
import buggy #  -> Import the library able to decode message from the radio signal
import time #  -> Import the library to manage time

buggy.addMessageListener(my_program) # allow to instantiate a program which are launch each time the buggy receive a message from the radio signal

def my_program(received_message)
    # *****************
    #    Your program
    # *****************

#You can decide the value of the received_message to chose what to do in your program.

#buggy.setDirection(direction) 

     #setDirection changes the buggy's wheels direction.
     #Arguments:
     #direction (integer): the buggy direction, must be in the range [-500, 500].

#buggy.setSpeed(speed)

      #setSpeed changes the buggy's wheels speed.
      #Arguments:
      #speed (integer): the buggy speed, must be in the range [-500, 500].

#buggy.setPan(pan)

       #setPan changes the camera's pan angle.
       #Arguments:
       #pan (integer): the camera's pan angle, must be in the range [-500, 500].

#buggy.setTilt(tilt)

    #setTilt changes the camera's tilt angle.
    #Arguments:
    #tilt (integer): the camera's tilt angle, must be in the range [-500, 500].

---


# Expert Tutorial
## Organigramme of the system
## Details of the native Python file
## Details of the C++ application
## Details of the program on the Arduino Shield 
