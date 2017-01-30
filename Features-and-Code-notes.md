# Code notes to add new features

### Send Server time (map time) from servers to clients

#### Use Packet "u" ("occasional update")
(SDL Ticks)

_ServerNetCode.cpp_ after `Packet occup(NULL, "u", sendpacketnum);`  
_ClientNetCode.cpp_ in `void ClientNetCode::ReadOccUpdate(stringstream& get)`