# 2026/03/16
* We are going to implement the Tag and the Gateway in hardware. For the tag, we are using the ESP32. For the Gateway, we use the Raspberry Pi Zero 2W.
* The tag´s code will be implemented in C++ using the Arduino framework. We can use the Arduino IDE to keep things simple.
* The Gateway´s code will still be in Python.
* The code for each device (node in the system) should have clear input/outputs, and those should be documented. That is so the people working on the other nodes know how to integrate.

# 2026/03/13
* For the tag, we are using the ESP32 dev board.

# 2026/03/05
* We are going to do the tag in Docker in C++ to make it easier to migrate later to HW. We need to make sure that we do good modularization.

# 2026/03/02
* Verbose function naming
* For Backend, we should have CRUD (Create, Read, Update, Delete) for every DB object.
* All Python functions should have `->` return type hints