Welcome to the python-flask-rpgpio wiki!

## Prerequisites
If you have installed [Raspbian Stretch with desktop and recommended software](https://www.raspberrypi.org/downloads/raspbian/), then you have what you need already installed; [Git](https://git-scm.com/), [RPi.GPIO](https://pypi.org/project/RPi.GPIO/) and [Python](https://www.python.org/).

## Installation
Clone this repo, using git or by downloading and extracting the [zip file](https://github.com/kirbycope/python-flask-rpgpio/archive/master.zip).

### Starting the Web App
Open the file `flaskapp.py` using Thorny and click 'Run'. Or, use the command-line if you prefer, `python devapp.py`. The service will start on `http://localhost:5000`.
<br>
*Note*: This will only work on a Raspberry Pi due to a check done by the Rpi.GPIO library.

### Developing the Web App on Non-RPi Devices
Open the file `devapp.py` using your favorite Python IDE. This file and its sibling `devblueprint.py` remove the references to the RPi.GPIO library thereby enabling the UI (and some of the API) to be available on non-Raspberry devices.

## Basics
The API is in the file `flaskblueprint.py`.
<br>
A web app `flaskapp.py` is provided to demonstrate the usage. The buttons on the page are setup as `OutputDevice`s, meaning that they can be turned on and off by alternating `HIGH` and `LOW` signals.
<br>
In the `Relay` example, the user can toggle on and off the different relays if the wiring and parts diagrams are followed.