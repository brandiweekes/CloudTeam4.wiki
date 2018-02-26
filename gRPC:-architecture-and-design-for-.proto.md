# SUFS .proto Guide   
Reference for RPC calls:   
   * See `Defining the service` : https://grpc.io/docs/tutorials/basic/csharp.html   
   
Documentation for usage and style:   
   * See `Language Guide (proto3)` : https://developers.google.com/protocol-buffers/docs/proto3   
      * provides information on: creating Message, value types, nested types, updating Messages, and others   
   * See `Style Guide` : https://developers.google.com/protocol-buffers/docs/style   
      * "This document provides a style guide for .proto files. By following these conventions, you'll make your protocol buffer message definitions and their corresponding classes consistent and easy to read."   
   

## one `.proto` per server: Namenode, Datanode
A `.proto` contains all `Services` that a server provides   
* a client of any type should be able to call upon this server through the defined `Services` contained in the `.proto`  
   
## Namenode .proto   
### clientUser requests blocks to write data on Datanodes   
* A simple RPC where the client sends a request to the server using the client object and waits for a response to come back, just like a normal function call.   
   * sends to Namenode: GetBlocksForCreateFile(numBlockReq, fileName, directoryPath)   
   * receives from Namenode: list of {blockID, replicationFactor, {DNids}}   
### clientDatanode sends a BlockReport   
* A simple RPC where the client sends a request to the server using the client object and waits for a response to come back, just like a normal function call.   
   * sends to Namenode: BlockReport(DNid, {BlockID, size})   
   * receives from Namenode: acknowledgment   
      *Namenode will need to update its BlockMap with the info sent from clientDatanode   
### clientDatanode sends a Heartbeat   
* A simple RPC where the client sends a request to the server using the client object and waits for a response to come back, just like a normal function call.   
   * sends to Namenode: Heartbeat(DNid)   
   * receives from Namenode: acknowledgement   
      * Namenode will need to update its HealthRecords upon receipt of HeartBeat()   
   
## Datanode .proto  
### clientUser requests to create a file on Datanode  
* A client-side streaming RPC where the client writes a sequence of messages and sends them to the server, again using a provided stream. Once the client has finished writing the messages, it waits for the server to read them all and return its response. You specify a client-side streaming method by placing the stream keyword before the request type.   
   * sends to Datanode foreach BlockID: CreateFile(128MBdata, BlockId, replicationFactor, {DNids})   
   * receives from Datanode: acknowledgement   
### clientNamenode requests Datanode to perform updates   
* A simple RPC where the client sends a request to the server using the client object and waits for a response to come back, just like a normal function call.   
   * sends to Datanode: HealthCheck(...//instructions for delete/replicate...)   
   * receives from Datanode: acknowledgement
### clientDatanode requests file replication on another Datanode  
* A client-side streaming RPC where the client writes a sequence of messages and sends them to the server, again using a provided stream. Once the client has finished writing the messages, it waits for the server to read them all and return its response. You specify a client-side streaming method by placing the stream keyword before the request type.   
   * sends to another Datanode: ReplicateBlock(...//file to replicate, stack of DNids to send next replication...)   
   * receives from the other Datanode: acknowledgement   