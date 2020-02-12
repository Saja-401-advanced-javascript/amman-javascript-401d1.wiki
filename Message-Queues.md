## Message Queues
  * Any connected client can “publish” a message into the server.
  * Any connected client can “subscribe” to receive messages by type

The Queue server is tasked with receiving any published message and then distributing it out to all connected and subscribed clients. It must further ensure that subscribed clients can “catch up” and pull down any messages that they might have missed during a period of disconnection with the server

### What is a message?
* A message is a package of information, categorized by queue and event
* queue - Which general bucket does this message belong
* event - What event has happened
* payload - data associated with the even

### Real Time vs Queued Messaging
*  “Real Time” messaging systems : messages are simply brokered by the server. They come in, are processed and are immediately broadcast out to subscribers.
* A true “Queue” :  will keep track of the delivery status of every event/message. Any broadcast that is not received by a subscriber will remain “in the queue” until it can be delivered. In this type of systems, rather than a broadcasting of messages, clients will likely “poll” the server to retrieve any messages “in the queue” for them, on their own timeline/schedule.