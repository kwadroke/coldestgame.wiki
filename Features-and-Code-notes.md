# Code notes to add new features

This is a living document for Devs. It will drastically change from time to time as new features are added. Occasionally it may be empty as no new features may be in development. 

### Send Server time (map time) from servers to clients

#### Use Packet "u" ("occasional update")
(SDL Ticks)

_ServerNetCode.cpp_ after `Packet occup(NULL, "u", sendpacketnum);`  
_ClientNetCode.cpp_ in `void ClientNetCode::ReadOccUpdate(stringstream& get)`

* Use above code section to Force 1st or 3rd person view on clients


### Send MOTD to clients on connect.

??


## Documentation building

Convert Wiki into HTML for doc viewing. 
use _dobuild_ to checkout and convert. Maybe have a master .md file with files to build so there can be some not included.