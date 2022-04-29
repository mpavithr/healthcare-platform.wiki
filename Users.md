### User Authentication

Within the home page, a user can use their email adress and password to sign in. There will be a button to sign in. When the button is pressed, it will take them to the homepage. 
If they do not have an account, they can create an account by filling in their user details after clicking the register button. Registering will store the email id and password in user authentication table on Firebase. Now when a user signs in, Firebase will check if the particular sign in details are registered in the system.

<img width="960" alt="signup" src="https://user-images.githubusercontent.com/42751267/165420526-1c1b8343-4f1e-42a9-89cd-a6de39d64f83.PNG">

<img width="960" alt="login" src="https://user-images.githubusercontent.com/42751267/165420554-c7a6986e-35a5-4087-b3f6-6ae986a7c8cf.PNG">

### Backend 

When registering, an API will be used to post the user data using django to a database located on AWS. This database will be the user database.
After logging in, an API will be used to get the user data using django from the user database located on AWS.
After logging in, an API will be used to get the list of all patients using django from the user database.
After logging in, an API will be used to get the list of all doctors using django from the user database.

### After signing in

The user will be taken to an appropriate user page (the second page of the application) depending on whether the user is a doctor or a patient.

If the user is a doctor, he will be able to view all the patients. If the user is a patient, he will be able to view all the doctors. There will be chat and device buttons and when clicking on their buttons, the user will be taken to different pages corresponding to the button clicked.

<img width="375" alt="doctor_homepage" src="https://user-images.githubusercontent.com/42751267/165420596-88afc2fb-a7d4-43bc-b878-21a30e0beceb.PNG">

<img width="378" alt="doctor_2" src="https://user-images.githubusercontent.com/42751267/165420613-b7d9dbdc-754c-4f89-98c3-1abd007c9b42.PNG">

