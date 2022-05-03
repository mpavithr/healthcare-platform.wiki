<img width="378" alt="chat" src="https://user-images.githubusercontent.com/42751267/165420633-54ec4c89-7080-467d-9c88-9dcc860f606d.PNG">

All chat rooms and chat messages are stored on the firebase database. This is a real time chat app.

### How chat rooms are created

A doctor can click on the chat button with any patient he wishes to chat to. When he or she clicks on a patient's chat, a unique room name will be created by concatenating the doctor's firebase id as well as the firebase id of the patient he wishes to speak to. The firebase ids were recieved via an API call.

Chat room name = "<firebase-id of doctor>_<firebase-id of patient>"

If this room name does not already exist on the firebase chat, a unique chat room with that chat room name is created and the chat room will be stored on the firebase chat database and thus the doctor and patient can chat with each other in this room. 

Same applies for patient. A patient can click on the chat button with any doctor he wishes to consult and a room name will be created in the same way etc. etc.

### Chat messages within a chat room

A doctor clicks on a chat button and a chat room name is created by concatenating the firebase ids of the doctor and the patient he wishes to chat to. If the chat room already exists on the firebase database, the doctor will be taken to that particular chat room. Otherwise, a new chat room will be created and the doctor will be taken to the new chat room.

Every time a chat is sent, it will be stored on the chat database on Firebase under the chat room it belongs to. Every time the doctor revisits a particular room, firebase will make an API call to GET the previous chats which are stored in the chat database on Firebase.

Same applies for patients. A patient can click on a chat button corresponding to any doctor and will be taken to that particular chat room.

### Backend

There will be a chat database on Firebase.

<img width="890" alt="chatdatabase" src="https://user-images.githubusercontent.com/42751267/166587858-242eeef9-81ad-462c-880e-b21438ee35f2.PNG">

### Chat screenshots

<img width="377" alt="chat1" src="https://user-images.githubusercontent.com/42751267/166587927-36efc39f-e87d-4a60-8456-51c5fa99e3b2.PNG">

<img width="379" alt="chat2" src="https://user-images.githubusercontent.com/42751267/166587928-0517296b-3ebf-47cc-a2d7-07abab1d8d02.PNG">

