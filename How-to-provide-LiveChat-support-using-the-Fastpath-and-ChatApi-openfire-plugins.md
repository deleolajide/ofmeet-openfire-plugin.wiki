In order to use the Fastpath and ChatApi plugins to provide LiveChat support from a web-site, an understanding of the roles and responsibilities of all participants is needed.

## Roles
<b>User</b> - The user requests a private conversation with a topic expert from a workgroup. The chat api receives and sends messages with the workgroup using the topic name. The topic name represents a general contact address which allows users to find topic experts to talk to without the need to know any particular expert's individual address. The chat api manages the interactions between users and experts.

Users can also have public open conversations with all available members of a workgroup via a multi-user chat room associated with the workgroup.

<b>Expert</b> is a member of the topic workgroup and can carry out conversations with users relating to that particular topic. Experts can belong to multiple topic workgroups at the same time. Experts can join open, but protected conversation chat rooms associated to the workgroups they belong to. 

## Responsibilities
Each participant is responsible for certain actions when using the chat expert queue client api.

<b>Users should:</b>
* Know the status of the workgroup queue before requesting a conversation. This information allows users to see if the workgroup is open or closed.
* Know the status of their request while in the request queue.
* Be able to cancel a chat request at any time.

<b>Workgroup agents should:</b>
* Assume the expert queue is always open.
* Be able to accept or reject chat requests.
* Indicate their availability for handling workgroup chats.

<b>The chat expert queue api:</b>
* Controls the topic workgroup request queue(s).
* Manages the updating of queue status information.
* Determines how users are queued and how queue requests are routed to experts. The queue routing algorithm is simple round-robin.

## User Actions
User determine the status of an expert queue by subscribing to queue status events. When a user is no longer interested in a topic, the user can unsubscribe for queue status events. While subscribed, the user will be informed when the queue changes status. For example, when the first expert in the workgroup joins and the queue becomes open or when the last expert leaves and the queue becomes closed.

To subscribe to an expert queue, perform a subscribeWorkgroup
````
this.messaging.subscribeWorkgroup("flowers");
````
To unsubscribe from an expert queue, perform an unsubscribeWorkgroup
````
this.messaging.unsubscribeWorkgroup("flowers");
````
Status events will arrive as onWorkgroupStatus messaging events. The workgroup/queue name and a true/false value to indicate if the queue is open or closed.
````
  messaging: {
    onWorkgroupStatus: function(event) {
             console.log("onWorkgroupStatus " + event.workgroup + " status is " + event.open);                
    }
  }
````

Users join an expert queue to wait for a chat with an expert. Once they have joined the queue, they may receive zero or more status updates as events from the client api informing them of their status in the queue. Users have the option to cancel their chat request at any time.

When an expert is ready to chat with the user, the user will receive a standard client groupchat <b>onInvitation</b> event to join a chat room. Receipt of this event indicates that the user is no longer in the queue and that they should join the chat room using the <b>joinMuc</b> client api method. Groupchat is used because it offers several advantages to user/expert conversations including:
* Allowing more than one expert to join the conversation (useful for bringing in external experts to join the conversation).
* Allowing topic managers to monitor conversations for quality of service.
* Allowing a convenient mechanism for bringing 'chatbot' services into the conversation (e.g. answering FAQs).

## User State Transitions
````
              +-------+
              | Start |<------+
              +-------+       |
                  |           |
                  | Join      |
                  v           |
             +---------+      |
      +----->| Queued  |      |
      |      +---------+      |
      | Status |  |  | Leave  |
      +--------+  |  +--------+
                  |
                  | onInvitation
                  v
            +-----------+
            | Chat room |
            +-----------+
````
A user requests to join an expert queue with the client api messaging joinWorkgroup method. The method requires two parameters. The first one is the expert workgroup topic name and the second parameter is a JavaScript object containing any application data to be passed to the expert that accepts the request. It should contain at least three object attributes called "question", "email" and "username"
````
this.bConnnection.messaging.joinWorkgroup("religion", 
{
     question: "what is the meaning of life",
     username: "dele.olajide",
     email: "dele@olajide.net"
})
````
Any errors will come later through the messaging onError event handler.

When a user no longer wishes to be in the queue,  call the leaveWorgroup metthod.
````
this.bConnnection.messaging.leaveWorkgroup("religion")
````
User status updates are contained in <b>onQueueStatus</b> event that updates the user on their queue position and estimated time. The <b>position</b> attribute is a non-negative integer indicating the number of queue entries that must be routed to an agent before the user is routed to an agent. A position of 0 (zero) indicates the user is currently being routed. Clients may use this information to display the current queue position to the user.

The queue time status is contained in a <b>time</b> attribute that updates the user with the estimated time until they will be routed to an agent. The time is a non-negative integer indicating the estimated number of seconds remaining before being routed. Binteo clients should assume the estimated time counts down at a rate of one per second between status updates. Clients may use this information to display the running estimated time to the user. The <b>identity</b> attribute identifies the user.

````
  messaging: {
             onQueueStatus: function(event) {
                 console.log("identity", event.identity);
                 console.log("position", event.position);
                 console.log("time", event.time);
             },
            onInvitation: function(event) 
            {
                console.log("inviter", event.inviter);
                console.log("reason", event.reason);

                this.bConnnection.messaging.joinMuc(event.conferenceId);
            }
  }
````
## Expert Actions
Experts join topic workgroup queues automatically during sign-in by the chat api. The expert will can start to receive offers to chat with users immediately. Chat offers will be made to the expert and the expert has the opportunity to accept or reject each offer. The chat api may also revoke an offer. For example, the chat server may revoke chat offers if the offer is not responded to within a certain period of time to ensure fast responses to user chat requests.

Once an offer has been accepted, the agent must wait for a messaging <b>onInvitation</b> event from the chat api and and handle accordingly.

## Expert State Transitions
````
              +-------+
              | Start |<---------+
              +-------+          |
                  |              |
                  | Offer        |
                  v              |
            +---------------+    |
            | Offer Pending |    |
            +---------------+    |
                 |  |  | Revoke  |
                 |  |  +-------->|
                 |  | Reject     |
          Accept |  +----------->|
                 v               |
            +--------------+     |
            | Chat Pending |     |
            +--------------+     |
                 |   | Revoke    |
          Invite |   +-----------+
                 V
              +-----------+
              | Chat room |
              +-----------+
````
An expert can query the chat api to find out which expert queue they belong to using the messaging <b>getWorkgroups</b> method. It takes a single callback parameter which is used to process the query results. The callback function is given a single JavaScript object for each expert topic workgroup containing the following attributes. 
<table>
<tr>
<td><b>Parameter</b></td>
<td><b>Attributes</b>
</td>
</tr>
<tr>
<td>workgroup</td>
<td>
The topic name of the workgroup
</td>
</tr>
<tr>
<td>chatRoom</td>
<td>
The dedicated persistent chat room for the workgroup experts. This can be used for internal group chats between all experts. The client application can decide to render this chat room for experts or not.
</td>
</tr>
</table>

````
this.bConnnection.messaging.getWorkgroups(function(topic) 
{
     console.log("Topic workgroup", topic.workgroup);
     console.log("Topic chat room", topic.chatRoom);
})
````

The chat server will continue to update the client about the status of all experts with the <b>onAgentStatus</b> event. Experts will also begin receiving <b>onNotifyQueue</b> events with an overview and details on the queue status and <b>notifyQueueDetails</b> for details about each expert queue.
````
  messaging: {
            onAgentStatus: function(event) 
            {
                console.log("workgroup/topic", event.workgroup);
                console.log("free?", event.free);
                console.log("userID", event.userID);
                console.log("startTime", event.startTime);
                console.log("question", event.question);
                console.log("username", event.username);
                console.log("email", event.email);
            },
            onNotifyQueue: function(event)
            {
                console.log("workgroup/topic", event.workgroup);
                console.log("free?", event.free);     
                console.log("count", event.count);        
                console.log("oldest", event.oldest);       
                console.log("waitTime", event.waitTime);        
                console.log("status", event.status);  // open, active, closed
             },                
             onNotifyQueueDetails: function(event)
             {
                console.log("workgroup/topic", event.workgroup);
                console.log("free?", event.free);     
                console.log("username", event.username);        
                console.log("position", event.position);       
                console.log("time", event.time);        
                console.log("joinTime", event.joinTime);               
             },
  }
````
The expert is offered a chat with a user. A successful offer results in the expert owning the offer, but does not mean it has accepted the chat. Accepting an offer is handled by calling the messaging <b>acceptOffer</b> method. The separation between offer and acceptance is made so that experts may receive offers while engaged in other activities (busy with other chats) and accept them at a later time.

````
  messaging: {
            onOffer: function(event) 
            {
                console.log("workgroup", event.workgroup);
                console.log("properties", event.properties);

                if (busy)
                      this.bConnnection.messaging.rejectOffer(event.workgroup, event.properties.jid, event.workgroup.id);            
                else
                      this.bConnnection.messaging.acceptOffer(event.workgroup, event.properties.jid, event.workgroup.id);            
           },

            onInvitation: function(event) 
            {
                console.log("inviter", event.inviter);
                console.log("reason", event.reason);
                
                this.bConnnection.messaging.joinMuc(event.conferenceId);
            }
}
````
The properties attribute also contains any application data passed from the user <b>joinWorkgroup</b> request.


How to initiate an ASK from patient to doctor using users "dele1" and"dele2"

1. **First create a Fastpath workgroup called "doctor" in Openfire and add "dele1" as the only agent**.
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask1.png)

2. **We will need SIP sessions to recieve async events for both users**. Open a normal browser window and a second "incognito" window. Navigate to https://playground.industrioushive.com:7443/apps/sip/audio.html in both windows. In the first window authenticate as "dele1/password" and as "dele2/password" in the second. Change the username/password to match the authenticated user and click login. Confirm the SIP sessions were created using Chrome log 
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask2.png)
or Openfire iHive FreeSWITCH sessions page.
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask3.png)

3. **Next we will make dele1 join the doctor workgroup to make it open and enable dele2 to ask questions from dele1**. First, we use the REST endpoint GET /restapi/v1/chat/assists (authenicated as user dele1/password) to query
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask4.png)
and then PUT /restapi/v1/chat/assists/{workgroup} to join
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask5.png)
Check openfire to confirm the workgroup is open and available
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask6.png)

4. **We are now ready to get dele2 to ask a question**. First we can use the REST endpoint GET /restapi/v1/ask/{userId} to query for Ask workgroups
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask7.png)
Then we use the following JSON payload to send a POST /restapi/v1/ask
````
{
  "emailAddress": "dele2@playground.industrioushive.com",
  "question": "what is the meaning of life",
  "userID": "dele2",
  "workgroup": "doctor"
}
````
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask8.png)

5. This where we handle async events in the SIP clients. User dele1 will be offered the question. This will appear as a JSON event that will look like this.
````
{
  "type": "offerReceived", 
  "workgroup":"doctor@workgroup.playground.industrioushive.com", 
  "id":"fhrtbf7", 
  "from":"dele2@playground.industrioushive.com/dele2", 
  "metaData": {"question":"what is the meaning of life","email":"dele2@playground.industrioushive.com","username":"dele2"}
}
````
dele1 must either accept or reject the offer using REST endpoint PUT /restapi/v1/chat/assists/{workgroup}/{offerId} or DELETE /restapi/v1/chat/assists/{workgroup}/{offerId}
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask9.png)

6. If dele1 rejects the offer, it is passed on to the next agent/expert in the workgroup. If he accepts, then fastpath will create a conference room for the chat/conversation and send an async event to both dele1 and dele2 with the details. Doctor dele1 will receive a JSON event that looks like this
````
{
    "type": "invitationReceived", 
    "password":"null", "room":"fhrtbf7@conference.playground.industrioushive.com", 
    "inviter":"doctor@workgroup.playground.industrioushive.com", 
    "to":"dele1@playground.industrioushive.com/dele1-1517855155225", 
    "from":"fhrtbf7@conference.playground.industrioushive.com", 
    "url":"https://playground.industrioushive.com:7443/ofmeet/r/fhrtbf7", "reason": "fhrtbf7"
}
````
The room name is the string before the "@" in the room address. In this example, fhrtbf7

patient dele2 will receive a JSON event that looks like this
````
{
    "type": "offer", "to":"dele2@playground.industrioushive.com", 
    "from":"fhrtbf7@conference.playground.industrioushive.com", 
    "url":"https://playground.industrioushive.com:7443/ofmeet/r/fhrtbf7", 
    "mucRoom": "fhrtbf7@conference.playground.industrioushive.com"
}
```` 
Again, the room name is the string before the "@" symbol in the from or mucRoom.

7. dele1 and dele2 are now ready to chat with each other. Use the REST POST /restapi/v1/chat/rooms/{roomName} to post a message to the chat room. The service is always "conference".
![](https://playground.industrioushive.com:7443/ofmeet-cdn/ask9.png)
To receive chat messages listen for the this JSON message
````
{
    "type": "groupchat", 
    "to":"dele1@playground.industrioushive.com/dele1-1517855155225", 
    "from":"fhrtbf7@conference.playground.industrioushive.com/dele1", 
    "body": "Test ZZZZZZZZZZZ"
}
```` 
use the other chatroom REST endponts to leave, add or invite other experts to the conversation.

 

