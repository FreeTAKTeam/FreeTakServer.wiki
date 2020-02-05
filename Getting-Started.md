# Getting Started
This chapter introduces some core concepts of TAKLib, including function annotations.

Be sure to read this chapter carefully, as the rest of the documentation may not make much sense otherwise.

## Installing and using TAKLib
TAKLib requires Python 3.0 or later to run. Once you’ve installed Python 3, install TAKLib using git:
```bash
git clone https://github.com/Tapawingo/TAKlib.git
cd TAKLib
```
Once TAKLib is installed you can use it by importing it to your project:
```python
from TAKlib import TAK
```
This will import the TAK class from TAKLib into your project. This means that you can now make a new server instance with:
```python
TAKServer = TAK("172.21.1.166", 8087)
```

## Example Server
The following is a simple example on how you can create a new server instance:
```python
# Imported modules
from TAKlib import TAK

# TAK connection defaults
HostAddress = "10.0.0.115"
HostPort = 8087

# Create server
TAKSock = TAK(HostAddress, HostPort)

# Create a server console
While True:

    # Grab user input
    Inp = input("Command: ")
    
    # If user enters "show clients" output connected clients
    if Inp == "show clients":
        print(str(TAKSock.getClients()))

    # If user enters "stop" stop the server
    if Inp == "stop":
        prompt = input("Are you sure(y/n)? ")
        if prompt == "y":
            TAKSock.close()
            break
```
## Functions
### TAK.start(host, [port])
Start the TAK server instance. The optional second argument is the port number, which defaults to the standard TAK port (8087). Don't try to start more than one instance.
### TAK.startHTTP(host [port])
Start the http server instance. The optional second argument is the port number, which defaults to the standard TAK http port (8080). Don't try to start more than one instance.

This function is called by [TAK.start](https://github.com/Tapawingo/TAKlib/wiki/Getting-Started#takstarthost-port) 
### TAK.setDebugLevel(debugLevel)
Set the debug level. This function is currently not implemented fully.
### TAK.getStdErr()
Return sys.stderr. This function is currently not implemented fully.
### TAK.close()
Cleanly stop the running server instance killing all created threads and closing all created sockets.
### TAK.sendTo(data, host, port)
Send Data to specific Client (must be connected to a existing TCPStream), returns true on success
### TAK.sendToAll(data)
Send Data to all Clients connected to the server instance, returns true on success
### TAK.getTAKSocket()
Return the TAK socket object used internally.
### TAK.getHttpSocket
Return the TAKhttp socket object used internally.
### TAK.getThreads()
Return all the thread IDs used internally.
### TAK.getClients()
Return all the connected clients.
### TAK.TAKFileno
Return the fileno() of the TAK socket object used internally.
### TAK.httpFileno()
Return the fileno() of the TAKhttp socket object used internally.
### TAK.listenForConnection(socket)
Listen for incoming connections and establish a TCP stream.

This function is called by [TAK.start](https://github.com/Tapawingo/TAKlib/wiki/Getting-Started#takstarthost-port)  and [TAK.startHTTP](https://github.com/Tapawingo/TAKlib/wiki/Getting-Started#takstarthttphost-port)
### TAK.newClient(connection, clientAdress)
Receive data from client and broadcast to all connected clients.

This function is called by [TAK.listenForConnection](https://github.com/Tapawingo/TAKlib/wiki/Getting-Started#taklistenforconnectionsocket)
### TAK.newHTTP(connection, clientAdress)
Receive client http/1.1 GET requests for server version and server config and respond with 200 OK.

This function is called by [TAK.listenForConnection](https://github.com/Tapawingo/TAKlib/wiki/Getting-Started#taklistenforconnectionsocket)