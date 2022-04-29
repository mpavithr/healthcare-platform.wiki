<img width="378" alt="chat" src="https://user-images.githubusercontent.com/42751267/165420633-54ec4c89-7080-467d-9c88-9dcc860f606d.PNG">

### User is a doctor

A doctor can click on the chat button with any patient he wishes to chat to. When he or she clicks on a patient's chat, a unique room will be created using django primary keys and thus the doctor and patient can chat with each other in this room. Every time a chat is sent, it will be stored on the chat database on Firebase. Every time the doctor revisits a particular room, an API call will be made to GET the previous chats which are stored in the chat database on Firebase.

### User is a patient

A patient can click on the chat button with any doctor he or she wishes to consult. When he or she clicks on a doctor's chat, a unique room will be created using django primary keys and thus the doctor and patient can chat with each other in this room. Everytime a chat is sent, it will be stored on the chat database on Firebase. Every time the patient revisits a particular room, an API call will be made to GET the previous chats which are stored in the chat database on Firebase.

### Backend

There will be a chat database on Firebase.

API call to GET the chats stored on Firebase database.
