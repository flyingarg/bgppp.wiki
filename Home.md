**SABR** is an BGP Router for only educational purpose. This is in no way intended for practical implementation. 

The **goals** of this project are : 

1. Create an environment for simulation of BGP router.
2. The application can simulate either a network of routers through one instance of the application. Or it can be used to simulate a group of individual routers, where each router is initiated using its own instance of the application. 
3. The application uses actual BGP packets to communicate between routers. This can be helpful in understanding BGP packets and their structure.
4. The application keeps track of various FSM states and tries to closely follow the BGP RFC.
5. Provide visual clues on the networks being mapped to the user.
6. Provide some adminstrative control to the users of the system once the application starts running.

The project **does not implement** the following : 

1. The application only handles the data plane. It does not implement the control plane of BGP, i.e. it does not implement the router tables on to the OS. It does not touch iptables or any related control plane applications.
2. This does not implement BGP events. 
3. It does not implement any of the BGP Timers other that the KeepAliveTimer.
4. BGP notifications are not implemented. However all the necessary classes need to implement notifications have been coded in.