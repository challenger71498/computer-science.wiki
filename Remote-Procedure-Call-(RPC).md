> TBD

# Port Mapper

Portmapper maps RPC program numbers to the TCP/IP ports on which their servers are listening. When an RPC server starts, it **picks** an available port, and then registers that port and what RPC program numbers it will serve with the portmapper daemon. When a client program needs to access a service, it first `#FFFFFF`queries the portmapper on the RPC server's host which reports the TCP and UDP port on which the server is listening, and then it contacts that port to request its service.<sup>[1]</sup>

# Stub

For RPCs, the stub converts its methods, request types, and response types into the forms used by the RPC system. But the actual processing of the RPC is done remotely. The stub is essentially just a usability feature to provide the appearance the remote method is present locally.<sup>[2]</sup>

Typically, a seperate stub exists for each seperate remote procedure.


***
[1] http://ibgwww.colorado.edu/~lessem/psyc5112/usail/network/services/portmapper.html

[2] https://stackoverflow.com/questions/69591494/why-is-the-term-stub-used-for-rpc