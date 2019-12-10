# Welcome to the kivy-calendar test tool wiki!

![IoT Main Image](https://github.com/SamsungResearchUK-IoT-Meetup/kivy-calendar/blob/master/assets/kivy.jpg)

This is the code, instruction, description, how to guides, wiki and project planning for a Kivy Calendar test tool. It uses the Kivy Python UI Framework to build a GUI that has a simple calendar.


## Python Virtual Environment
First things first. Before cloning the repo you should setup a python virtual environment so that nothing used in this project will inter-fear with anything else you are working on. If you are new to setting up python virtual environments go to our [Python Setup Wiki](https://github.com/SamsungResearchUK-IoT-Meetup/multimode_sensor_platform/wiki/Python-Setup) page and follow the instructions. However make sure you setup your virtual environment using a name you wish to call your project, not for 'multimode_sensor_platform' project which is described in the example page. We used Python 3.6, hence to create our virtual environment:

```bash
   $> mkvirtualenv --python=/usr/bin/python3.6 kivy_venv
   $> workon kivy_venv
   (kivy_venv) nherriot@Zenbook-UX32A ~/virtalenv/kivy_venv/
   $> mkdir project && cd project
```


## Setting Up Project
The **kivy_calendar** project is a simple GUI that takes in user data from a **New Meeting** user interface and displays on a **Calendar**. It provides a simple event driven interface. The project is left so that the calendar data can be used to be stored, manipulated or converted with other software programs or packages. Once you have setup your virtual environment (we will assume a project name of kivy_venv for the rest of this document) clone this repo:

```bash
   $> git clone https://github.com/SamsungResearchUK-IoT-Meetup/kivy-calendar.git
   $> cd kivy-calendar
```


## Installing Kivy And Other Software Packages
The **kivy-calendar** application uses python 3.6 and Kivy 1.11. To install all the required pacakges use *pip*. There is a requirements file within the repo that contains all the installed python packages. To install all the python packages do:

```bash
   $> pip install -r requirements.txt
```

## Running The Application
The application can be run by going to the calendar dir to run the Samsung calendar python script like:

```bash
   $> cd calendar
   $> python samsungcalendar.py
   [INFO   ] [Logger      ] Record log in /home/nherriot/.kivy/logs/kivy_19-12-09_104.txt
   [INFO   ] [Kivy        ] v1.11.1
   [INFO   ] [Kivy        ] Installed at "/home/nherriot/virtalenv/kivy_venv/lib/python3.6/site-packages
   /kivy/__init__.py"
   [INFO   ] [Python      ] v3.6.9 (default, Jul  3 2019, 15:36:16) 
   [GCC 5.4.0 20160609]
   [INFO   ] [Python      ] Interpreter at "/home/nherriot/virtalenv/kivy_venv/bin/python"
   [INFO   ] [Factory     ] 184 symbols loaded
   [INFO   ] [ImageLoaderFFPy] Using ffpyplayer 4.3.0
   [INFO   ] [Image       ] Providers: img_tex, img_dds, img_sdl2, img_ffpyplayer, img_gif (img_pil ignored)
   ...
   ...
   ...
   [INFO   ] [MTD         ] Read event from </dev/input/event6>
   [INFO   ] [Base        ] Start application main loop
   [WARNING] [MTD         ] Unable to open device "/dev/input/event6". Please ensure you have the appropriate
   permissions.
```
The first GUI should look something like this:

![New Meeting UI](https://github.com/SamsungResearchUK-IoT-Meetup/kivy-calendar/blob/master/documents/storyboard/new-meeting-dialogue.png)



## Layout Managers
There are 2 main GUI's. One for creating a meeting. The other for viewing your meeting on a calendar output. This section of the Wiki explains the main functions of the GUI software components and where to bind code to.
### New Meeting Layout Manager
The new meeting Layout manager is a set size UI (550w x 750h) pixels containing 3 sub layout managers within a BoxLayout manager for the main window shown below:

![New Meeting Layout Manager](https://github.com/SamsungResearchUK-IoT-Meetup/kivy-calendar/blob/master/documents/storyboard/new-meeting-layout.png)

### Calendar Layout Manager
TODO


## Binding Points



## Project Files


