`painlessMesh` creates a mesh network that is independent from any other/wider network. If you want to get information from your mesh to the wider network a bridge is currently needed. There are a couple of options.

1. Have two devices communicate via the serial connection. One of them is a node to the mesh and the second one would be connected to the other network. 
2. Use a linux computer (raspberry pi) with the [easyMeshed library](github.com/BlackEdder/easyMesheD), which allows the raspberry pi to act like a end node. That node connects to the mesh and all other nodes on the mesh can send their data to the raspberry pi. This requires the raspberry pi to have two wifi devices though, one to connect to the mesh network, the other to the wider network.

## Future improvements

We are working in !33 on a third approach. This approach will have a node that joins the wider network and connects to a pre-specified server (raspberry pi?). The server will receive messages from the node and parse them. This approach is basically an improvement of the second approach highlighted above, which does not rely on the server having two wifi devices.

