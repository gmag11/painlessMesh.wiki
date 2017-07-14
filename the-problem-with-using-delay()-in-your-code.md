Using `delay()` in your code causes the node to pause completely. This causes problems, because `painlessMesh` actually needs to run various tasks in the background. If these tasks are not run then the node will lose connection with the rest of the mesh. 

Instead of using `delay()` we recommend using something the task scheduler. For an example see taskSendMessage in our [basic example](https://gitlab.com/BlackEdder/painlessMesh/blob/master/examples/basic/basic.ino).

Another possible approach is highlighted here:
https://playground.arduino.cc/Code/AvoidDelay