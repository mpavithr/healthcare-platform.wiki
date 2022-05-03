### User Authentication

Within the home page, a user can use their email adress and password to sign in. There will be a button to sign in. When the button is pressed, it will take them to the homepage. 
If they do not have an account, they can create an account by filling in their user details after clicking the register button. Registering will store the email id and password in user authentication table on Firebase. Now when a user signs in, Firebase will check if the particular sign in details are registered in the system.

<img width="376" alt="signup1" src="https://user-images.githubusercontent.com/42751267/166584972-7c4f1821-7306-4cca-a0c9-4b62e80f7977.PNG">

<img width="378" alt="signup2" src="https://user-images.githubusercontent.com/42751267/166584973-86a630ce-3359-4f55-a597-280655871d72.PNG">

<img width="379" alt="login1" src="https://user-images.githubusercontent.com/42751267/166584970-8d485518-a2f5-45ee-86bb-ace0d7f7c0f2.PNG">

<img width="376" alt="login2" src="https://user-images.githubusercontent.com/42751267/166585486-8c67b285-b4d9-4aaa-8844-9e8d175683c0.PNG">


### Backend 

When registering, an API will be used to post the user data using django to a database located on AWS. This database will be the user database.
After logging in, an API will be used to get the user data using django from the user database located on AWS.
After logging in, an API will be used to get the list of all patients using django from the user database.
After logging in, an API will be used to get the list of all doctors using django from the user database.

### After signing in

The user will be taken to an appropriate user page (the second page of the application) depending on whether the user is a doctor or a patient.

If the user is a doctor, he will be able to view all the patients. If the user is a patient, he will be able to view all the doctors. There will be chat and device buttons and when clicking on their buttons, the user will be taken to different pages corresponding to the button clicked.

When the user is a doctor:

<img width="375" alt="doctor_homepage" src="https://user-images.githubusercontent.com/42751267/165420596-88afc2fb-a7d4-43bc-b878-21a30e0beceb.PNG">

<img width="378" alt="doctor_2" src="https://user-images.githubusercontent.com/42751267/165420613-b7d9dbdc-754c-4f89-98c3-1abd007c9b42.PNG">

When the user is a patient:

<img width="375" alt="patient1" src="https://user-images.githubusercontent.com/42751267/166586216-67028d8d-3bbe-43ec-845f-f5f114fb5291.PNG">

<img width="375" alt="patient2" src="https://user-images.githubusercontent.com/42751267/166586217-b7d42313-0e23-4fa0-b64c-49d04028ecb7.PNG">

P.S. Ignore the weird doctor names
