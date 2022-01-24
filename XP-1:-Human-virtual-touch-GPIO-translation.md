
## Experiment  1: Human virtual touch GPIO translation 

![ezgif-7-c2508e0427](https://user-images.githubusercontent.com/444888/150306532-bf11af13-1b0a-4d2d-97e4-647b6105a7b3.gif)


So can we make a simple light turn on and off in the real world from an event we take in the virtual world? 
>Like a Virtual-Reality-Connective-Tissue equivalent of a `hello world` app?

For this we will need 4 things:
* some buttons in a virtual world
* a way for the user to interact with the buttons
* a way for the buttons to communicate with an external real-world device (rest API) 
* a 2nd device in the real world to respond to visual events

## Buttons and firing events

get images for the buttons---

Now that we have our buttons we want to attach REST post events to them

```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEditor;
using Models;
using Proyecto26;
using UnityEngine.Networking;

private RequestHelper currentRequest;

private void LogMessage(string title, string message) {
  #if UNITY_EDITOR
  Debug.Log(message);
  #else
  Debug.Log(message);
  #endif
}

public void TurnLightOn() {
  /// post code here

  currentRequest = new RequestHelper {
    Uri = "http://10.0.0.188:8888/relays/3",

      Body = new Post {
        state = true,

      },
      EnableDebug = true
  };
  RestClient.Post < Post > (currentRequest)
    .Then(res => {

      // And later we can clear the default query string params for all requests
      RestClient.ClearDefaultParams();

      this.LogMessage("Success", JsonUtility.ToJson(res, true));
    })
    .Catch(err => this.LogMessage("Error", err.Message));

}

public void TurnLightOff() {
  /// post code here

  currentRequest = new RequestHelper {
    Uri = "http://10.0.0.188:8888/relays/3",

      Body = new Post {
        state = false,

      },
      EnableDebug = true
  };
  RestClient.Post < Post > (currentRequest)
    .Then(res => {

      // And later we can clear the default query string params for all requests
      RestClient.ClearDefaultParams();

      this.LogMessage("Success", JsonUtility.ToJson(res, true));
    })
    .Catch(err => this.LogMessage("Error", err.Message));

}
````

## Raspberry pi

The first thing we need todo is to connect a relay to a light bulb

![pi_controlling_objects_wiring](https://user-images.githubusercontent.com/444888/150848618-47cad787-bd35-4fe3-ac95-0a8eead031db.jpeg)

![Image from iOS](https://user-images.githubusercontent.com/444888/150307233-bdf7d046-8547-4195-9ed6-73dbd185a517.jpg)


Cool now that thats all setup lets get a node server runnning with a REST API to toggle the relay values
```
const fs = require('fs');
const http = require('http');
const gpio = require('onoff').Gpio;

const relays = [
  new gpio(26, 'out'),
  new gpio(20, 'out'),
  new gpio(21, 'out')
];

const allRelaysOff = () => {
  relays.forEach(relay => relay.writeSync(0));
};

const relayServer = (request, response) => {
  let requestBody = '';

  request.on('data', chunk => {
    requestBody = `${requestBody}${chunk.toString()}`;
  });

  request.on('end', () => {
    // Check request method is valid.
    if (!['GET', 'POST'].includes(request.method)) {
      response.writeHead(500);
      response.end('Bad request.');
      return;
    }

    if (request.url === '/') {
      console.log('Home page requested.');
      fs.readFile('index.html', (error, content) => {
        response.writeHead(200, { 'Content-Type': 'text/html' });
        response.end(content, 'utf-8');
      });

      return;
    }

    if (['/relays/1', '/relays/2', '/relays/3'].includes(request.url)) {
      response.writeHead(200);
      let relayNumber = parseInt(
        request.url.substring(request.url.length - 1),
        10
      );

      // Take 1 off of relayNumber as arrays are indexed.
      relayNumber = relayNumber - 1;

      if (request.method === 'POST') {
        // Parse the request body JSON.
        try {
          const r = JSON.parse(requestBody);

          if (r.state === true) {
            relays[relayNumber].writeSync(1);
            console.log(`Switched relay ${relayNumber} on.`);
          } else if (r.state === false) {
            relays[relayNumber].writeSync(0);
            console.log(`Switched relay ${relayNumber} off.`);
          } else {
            response.writeHead(500);
            response.end('Bad request.');
            return;
          }
        } catch (e) {
          response.writeHead(500);
          response.end('Bad request.');
          return;
        }
      }

      // Return true if the relay is on, otherwise false.
      response.end(relays[relayNumber].readSync() === 1 ? 'true' : 'false');
      return;
    } else {
      // If we get to here, we have an unknown request.
      response.writeHead(404);
      response.end('Not found.');
    }
  });
};

// Turn off all relays on start up.
allRelaysOff();

// Create a web server and listen on 8888.
http.createServer(relayServer).listen(8888);

// Handle Ctrl+C exit cleanly by turning off all relays.
process.on('SIGINT', () => {
  allRelaysOff();
  process.exit();
});

```

![Screen Shot 2022-01-20 at 1 58 53 AM](https://user-images.githubusercontent.com/444888/150306562-a3c2f98e-9790-49e3-8add-ea4a5c51793b.png)

Test the endpoints via POSTMAN
![Screen Shot 2022-01-20 at 1 59 21 AM](https://user-images.githubusercontent.com/444888/150306592-528281ac-6e14-4c7f-867c-88d9ba7be310.png)

Start the VR project in via Air Link in UNtil and make sure the POST endpoints and pinted to the PI IP adress and boom! 


![ezgif-7-c2508e0427](https://user-images.githubusercontent.com/444888/150306532-bf11af13-1b0a-4d2d-97e4-647b6105a7b3.gif)