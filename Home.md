### Architecture

The architecture consists of 3 main entities:

  ![Architecture](/glome/glome_key_pebble/wiki/simple_architecture.png)

 * watchapp running on the Pebble watch
 * JS code running on a phone within the Pebble app's JS sandbox
 * Glome backend server

Communication between the watchapp and the JS code is done based on
Pebble's AppMessaging. An extandable, self defined protocol is
implemented for bi-directional communication (see below).

The JS code implements [Glome's API](http://api.glome.me/apidocs/).
All calls are asynchronous. When a response is received from the backend
then the JS code will send a command to the watchapp with payload
included.

For reference please read detailed documentation on Pebble's AppMessage:

 * [C side](https://developer.getpebble.com/docs/c/Foundation/AppMessage/)
 * [JS side](https://developer.getpebble.com/guides/pebble-apps/pebblekit-js/js-app-comm/)

### 1st run flowchart

### Communication protocol
