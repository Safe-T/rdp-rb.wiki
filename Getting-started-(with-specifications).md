# How to start and read the resources of RDP?

The main specification of RDP is named [MS-RDPBCGR](https://msdn.microsoft.com/en-us/library/cc240445/). The name is actually an abbreviation for "Remote Desktop Protocol: Basic Connectivity and Graphics Remoting".

In order to begin and work with the RDP, it is mandatory to implement that specification.
It points out to additional specifications and standards, such as [x.224](http://www.itu.int/rec/T-REC-X.224-199511-I/) by the ITU.

## Some Understanding of RDP idea
RDP was started as implementation of an ITU standard for sharing content over the network: https://en.wikipedia.org/wiki/T.120 .

Later on, Microsoft has changed it to be something much easier and closer to what we know today.

## Negotiation Graph
In order for us to understand what are the stages of communication, we can look at the current graph:

    client                                                                    server
       |                                                                         |
       |-----------------------X.224 Connection Request PDU--------------------->|
       |<----------------------X.224 Connection Confirm PDU----------------------|
       |-------MCS Connect-Initial PDU with GCC Conference Create Request------->|
       |<-----MCS Connect-Response PDU with GCC Conference Create Response-------|
       |------------------------MCS Erect Domain Request PDU-------------------->|
       |------------------------MCS Attach User Request PDU--------------------->|
       |<-----------------------MCS Attach User Confirm PDU----------------------|
       |------------------------MCS Channel Join Request PDU-------------------->|
       |<-----------------------MCS Channel Join Confirm PDU---------------------|
       |----------------------------Security Exchange PDU----------------------->|
       |-------------------------------Client Info PDU-------------------------->|
       |<---------------------License Error PDU - Valid Client-------------------|
       |<-----------------------------Demand Active PDU--------------------------|
       |------------------------------Confirm Active PDU------------------------>|
       |-------------------------------Synchronize PDU-------------------------->|
       |---------------------------Control PDU - Cooperate---------------------->|
       |------------------------Control PDU - Request Control------------------->|
       |--------------------------Persistent Key List PDU(s)-------------------->|
       |--------------------------------Font List PDU--------------------------->|
       |<------------------------------Synchronize PDU---------------------------|
       |<--------------------------Control PDU - Cooperate-----------------------|
       |<-----------------------Control PDU - Granted Control--------------------|
       |<-------------------------------Font Map PDU-----------------------------|
       
