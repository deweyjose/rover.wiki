It's a pretty simple architecture. All control software is written in Python. I'm using Flask as for web services. When I say simple I mean craigs-list-with-inverse-color-scheme simple. Celery is used as the Task Queue with a Redis backing.

The Raspberry Pi GPIO pins are used for communication with the Ion Motion motor controller as well as the HC-SR04(s) sonic range controllers.

* Raspberry Pi
* Ion Motion 2/7a motor controller
* Python control module
* Flask web services
* Celery Task Queue
