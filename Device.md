
### User is a patient

When the patient clicks on the device button, he or she will be taken to a page where they can fill out one self recorded measurement they have taken. The page will ask them for machine ID (1: Thermometer, 2: BP Monitor, 3: Glucometer, 4: Weighing machine, 5: Height machine) ie what machine are they using, date assigned ie the date the patient was assigned to take the self recorded measurement, date returned ie the date the patient took the measurement, and the actual measurement value. When the user clicks the button send measurement, a django POST API will be used to post the patient's measurements to the database. 

<img width="377" alt="devicepatient" src="https://user-images.githubusercontent.com/42751267/166591205-c3c61cbd-0e68-4029-90e7-d2e7c27265fd.PNG">

<img width="376" alt="devicepatient2" src="https://user-images.githubusercontent.com/42751267/166591209-cbd27a38-ae52-49c0-9a25-e08daee6d510.PNG">


### User is a doctor

From the home page, the doctor can click on any patient's device button and will be taken to a device page where the doctor can GET measurement data associated with the patient from the database on AWS via an API call made through Django.

<img width="370" alt="devicedoctor" src="https://user-images.githubusercontent.com/42751267/166591226-f8f7feac-03b0-4d07-a40f-f348f817b511.PNG">


### Backend

API call to POST measurement data on the device database on AWS server via Django.
API call to GET measurement data from the device database on AWS server via Django.