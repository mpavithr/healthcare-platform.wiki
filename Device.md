
### User is a patient

The device page will consist of fields where the user can POST measurement data which will be handled by the backend code and placed in the device database on AWS server via Django.

### User is a doctor

From the home page, the doctor can click on any patient's device button and will be taken to a device page where the doctor can GET measurement data associated with the patient from the database on AWS via an API call made through Django.

### Backend

API call to POST measurement data on the device database on AWS server via Django.
API call to GET measurement data from the device database on AWS server via Django.