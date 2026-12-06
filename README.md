# CS457-networking-project README
> Networking project for CS457 at CSU. The chosen project implements a Battleship game on a 10 x 10 board with two client nodes and a server node running in real time. Client nodes participate in the game choosing points on the enemy's board to fire at, Server node is responsible for maintaining game state, concurrency and synchronization between clients, and implementing a stateful disconnect and reconnect protocol if needed during a game session.

> The project starts with a series of design documents including State of Work, FSM, Protocol, Concurrency, and AI Prompting Strategy to lay out the high level design logic for the game logic, client, and server node behavior, as well as networking protocols. Once the design docs are implemented, code generation is done via Claude Code to generate client.py and server.py Python scripts executing the needed logic for the nodes on the network and fulfill the required spec.

> Once the code is tested and verified locally, a CML environment is set up to run the project in real time on a network with two Apline Linux nodes for Client1 and Client2, an Apline Linux node for Server, and and iOSV Router acting as both a DHCP server and an Authoritative DNS server to facilitate connection on the network and packet routing in real time during a game session.

> Finally a project summary document is procuded along with a project summary video. **All of the design and project summary documents can be found in the docs directory. The client.py and server.py scripts are found in the code directory.**
