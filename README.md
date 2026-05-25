This project demonstrates the implementation and configuration of a complex IP network consisting of multiple Autonomous Systems (AS), interconnected using a combination of OSPF and BGP routing protocols.

OSPF is used as the Interior Gateway Protocol (IGP) within AS100 and AS200 to ensure efficient internal routing and reachability between routers inside the same domain. Between different autonomous systems, eBGP is used to exchange external routing information and enable inter-domain communication.

iBGP is configured within AS200, where a route reflector (R6) is used to reduce the need for a full mesh topology. R6 acts as the route reflector, while R3 and R9 function as route reflector clients. This design eliminates the requirement for a full iBGP mesh among all routers in AS200. The route reflector design reduces the number of required iBGP sessions to 5.

Local Preference is configured in AS100 for the route toward 8.8.8.8 to influence path selection. As a result, traffic from AS100 to AS400 is forced to exit via AS300 instead of the default path through AS200. However, traffic from AS300 toward AS200 prefers a path through AS200 when reaching AS200, creating asymmetric routing behavior as intended.
