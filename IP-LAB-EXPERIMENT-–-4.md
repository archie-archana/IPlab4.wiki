1.TCP analysis 

![image](https://github.com/archie-archana/IPlab4/assets/140914702/7421e8c9-a5af-43f0-8cef-1e2a2b4b5003)


a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?

 *  Source Address: 192.168.1.102
 *  Source Port: 1161

b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?

*  Destination Address: 128.119.245.12
*  Destination Port: 80

c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?
   
![image](https://github.com/archie-archana/IPlab4/assets/140914702/4ab3d02b-2f15-4613-8436-f6426827e8fe)

   * The sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu. -- ** Sequence Number: 0 **   (relative sequence number)

   * The SYN flag is set to 1 and it indicates that this segment is a SYN segment


d. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?

![image](https://github.com/archie-archana/IPlab4/assets/140914702/450ccda1-5606-4cb1-826b-1ac277d9f6ff)


   * The sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN
     Sequence Number: 1    (relative sequence number) in this trace.

   * The value of the Acknowledgement field in the SYNACK segment is 1.The value of the ACKnowledgement field in the SYNACK segment is determined by Gaia.cs.unmass.edu by adding 1 to the initial sequence number of SYN segment from the client computer(sequence number of SYN segment initiated by client is 0)


e. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.


![image](https://github.com/archie-archana/IPlab4/assets/140914702/1b8b45c0-2302-458c-96c1-766e507502bb)


![image](https://github.com/archie-archana/IPlab4/assets/140914702/69444102-67cc-4ee7-879c-77b88daa4cf2)

  
  * Sequence Number: 1    (relative sequence number)

f. Plot the RTT graph using Wireshark.


![image](https://github.com/archie-archana/IPlab4/assets/140914702/8d84c1ae-7663-474a-94ab-445100c065c3)

g. What is the length of each of the first six TCP segments (HTTP POST)?


The length of 1st TCP segments is 565 bytes and following 5 TCP segments is 1460 bytes

![image](https://github.com/archie-archana/IPlab4/assets/140914702/6d1c8bfc-74c3-4470-bf6b-48c8bae9026f)









