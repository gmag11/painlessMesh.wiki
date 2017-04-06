# Little about section
Example code for setting up `painlessMesh` <-> `MQTT` bridge using one ESP8266 and one PC(e.g. Raspberry Pi) using python script on host machine...

The second example is not completed yet(and may be left like that). It is just startup for new projects as the communication in every project is specific to it. The main logic is done - the only thing left is to finish the code left as comments.


# Bridge Setup Example *(ESP8266 <-> PC(running python) <-> MQTT)*

Coming soon...


# Bridge Setup Example 2 *(ESP8266 <-> Wi-Fi) with dynamic bridge-node*
`main.cpp`
```
#include "painlessMesh.h"
#define   MESH_PREFIX     "whateverYouLike"
#define   MESH_PASSWORD   "somethingSneaky"
#define   MESH_PORT       5555

painlessMesh  mesh;

/*
 * Gitlab Variables ------------------------------------------------------------
 */

#define BRIDGE_TEST_MIN_INTERVAL 30000  // 30s
#define BRIDGE_TEST_MAX_INTERVAL 360000 // 360s -> 6min
#define BRIDGE_RESPONSE_TIMEOUT  10000  // 10s response delay is fine if the mesh is very long

bool waitingForBridgeResponse = false;  // Are we waiting for bridge response
bool amIBridge = false;                 // Am I the bridge?
uint32_t bridgeId;                      // Keep the bridge id here
uint32_t requestBridgeInterval = 30000; // Changes further in the execution
uint32_t previousBridgeMillis = 0;


/*

Generate random interval
Test for bridge in the interval based on lastBridgeTest only when we are not waiting for response
If we do not recieve response we mark amIBridge = true;
Else we fill the bridgeId and mark waitingForBridgeResponse = false;
Repeat again...

*/



/*
 * Callback functions ----------------------------------------------------------
 */
void receivedCallback( uint32_t from, String &msg ) {
  Serial.printf("startHere: Received from %u msg=%s\n", from, msg.c_str());

  if(!amIBridge) {
    // If recieved "BRIDGETALKING12345678"
      // previousBridgeMillis = millis();
      // waitingForBridgeResponse = false;
      // bridgeId = 12345678;

  } else {
    // if recieved "HELLOBRIDGE"
      // Send broadcast message with payload "BRIDGETALKING12345678" where 12345678 is the bridge nodeId
    // else
      // Listen for messages from mesh and send them to MQTT
  }
}
void newConnectionCallback(uint32_t nodeId) {
    Serial.printf("--> startHere: New Connection, nodeId = %u\n", nodeId);
}
void changedConnectionCallback() {
    Serial.printf("Changed connections %s\n",mesh.subConnectionJson().c_str());
}
void nodeTimeAdjustedCallback(int32_t offset) {
    Serial.printf("Adjusted time %u. Offset = %d\n", mesh.getNodeTime(),offset);
}



/*
 * Main functions --------------------------------------------------------------
 */

void setup() {
  Serial.begin(115200);

  //mesh.setDebugMsgTypes( ERROR | MESH_STATUS | CONNECTION | SYNC | COMMUNICATION | GENERAL | MSG_TYPES | REMOTE ); // all types on
  mesh.setDebugMsgTypes( ERROR | STARTUP );  // set before init() so that you can see startup messages
  mesh.init( MESH_PREFIX, MESH_PASSWORD, MESH_PORT );
  mesh.onReceive(&receivedCallback);
  mesh.onNewConnection(&newConnectionCallback);
  mesh.onChangedConnections(&changedConnectionCallback);
  mesh.onNodeTimeAdjusted(&nodeTimeAdjustedCallback);


  // new things below
  requestBridgeInterval = random(BRIDGE_TEST_MIN_INTERVAL, BRIDGE_TEST_MAX_INTERVAL);
}

void loop() {
  mesh.update();

  if(!amIBridge) {
    unsigned long currentBridgeMillis = millis();
    if (currentBridgeMillis - previousBridgeMillis > requestBridgeInterval && !waitingForBridgeResponse) {
      previousBridgeMillis = currentBridgeMillis;
      waitingForBridgeResponse = true;

      // Send broadcast request to bridge with payload "HELLOBRIDGE"

      // Update the interval to new random value
      requestBridgeInterval = random(BRIDGE_TEST_MIN_INTERVAL, BRIDGE_TEST_MAX_INTERVAL);
    }

    // Test if the bridge response timed out
    currentBridgeMillis = millis();
    if(currentBridgeMillis - previousBridgeMillis > BRIDGE_RESPONSE_TIMEOUT && waitingForBridgeResponse) {
      // I am the boss now !!! :)
      waitingForBridgeResponse = false;
      amIBridge = true;

      // Send broadcast message with payload "BRIDGETALKING12345678" where 12345678 is the bridge nodeId
    }
  } else {
    // I am the bridge
    // Listen for messages from MQTT and send them to mesh
  }
}

```
