Python GUI Alarm Clock
  
  A simple desktop alarm clock application built with Python, Tkinter, and Pygame. Set an alarm time, and it will play a sound when the time is reached.

Features

  Simple Interface: Easy-to-use GUI built with Tkinter.
  
  Time Selection: Dropdown menus to select the hour, minute, and second.
  
  Background Operation: Uses Python's threading module to check the time in the background without freezing the app.
  
  Audio Alarm: Plays a sound file (sound.wav) when the set time matches the current time.
  
  Stop Function: A "Stop Alarm" button to silence the alarm after it goes off.

Requirements

  Python 3.x
  
  Pygame: Used for playing the alarm sound.
  
  Tkinter: Usually included with Python, used for the GUI.

  A sound file: You must have a sound file named sound.wav in the same directory as the Python script.

Installation & Setup
  
  Clone or Download:
  Get the Python script from this repository.
  
  Install Pygame:
  You must install the pygame library. You can do this using pip:

    pip install pygame


  Add Alarm Sound:
  Find a sound file you want to use for the alarm, rename it to sound.wav, and place it in the same folder as the alarm.py script.
  
How to Use
  
  Run the application:

    python alarm.py

  Set the Alarm:
  
  Use the three dropdown menus to select the desired hour, minute, and second. (The time is in 24-hour format).

Activate:

  Click the "Set Alarm" button. The alarm is now active and will check the time every second.

Stop the Alarm:

  When the alarm goes off, the sound.wav file will play. Click the "Stop Alarm" button to silence it.

Project Files

    .
    ├── alarm.py       # The main Python script
    ├── sound.wav      # The alarm sound file (you must provide this)
    └── README.md      # This file
