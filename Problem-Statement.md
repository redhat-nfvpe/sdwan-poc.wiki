SD-WAN/VPN Use Case

SDWAN Goals:

1) Construct and manage tunnels between closed user group in order to isolate their network traffic/identities/etc...

2) Manage overlay network paths between end points
   a) CRUD operations
   b) optimize (i.e.: WAN optimization stuff)
   c) lifecycle management of end point gateways

3) 

Base components:

BSS/OSS Simulation application to drive work orders.

ONAP (SDNC, APPC, etc...)
https://wiki.onap.org/display/DW/Architecture

ODL (Controller)
  Understand Network Topology

SDWAN Application
   Understand SDWAN overlay network topology
   Manage connected endpoints (these can be lifecycle managed by ONAP/VNFi or externally connected to SDWAN application via gw?)

VPP (high performance L3 forwarder)

Assumptions and Preconditions for "time 0":
  These components are actively installed/executing/ready awaiting work orders from the BSS/OSS application:
 
  1) Network topology and models are pre-installed
  2) ONAP is active/running
  3) Controller/application running


Target Deployment Architecture

Case (0):

simulated host -- Endpoint (VNF) --- VPN Tunnel ---  Endpoint (VNF) -- simulated host
                                  
Goal: generate traffic between simulated hosts that traverse the VPN tunnel

This is essentially the ONAP Enterprise vCPE use case described here:

https://wiki.onap.org/display/DW/Use+Case+proposal%3A+Enterprise+vCPE

Question: Need to have external VNF (vCPEs) to be able to attach to SDWAN remotely.

Assumptions: This phase will not include complete integration with ONAP.
             The SDWAN Application (i.e.: SDNWAN controller) is some application that interfaces with ODL's RestConf API.  How this is lifecycle managed/etc... is TBD.
             vCPE deployed manually and configured manually (except for SDWAN tunnels)

Case (1): 
                                   SDWAN Application 
simulated host A -- Endpoint (VNF/VPP instance) --- VPN Tunnel ---  Endpoint (VNF/VPP) -- simulated host C
simulated host B -- Endpoint (VNF/VPP ----|

Goal: SDWAN App manipulates network overlay topology across vCPEs

Note: 



