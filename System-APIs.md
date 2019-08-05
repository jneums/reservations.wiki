We will be using REST to expose the functionality of our service.
Here we define the functions for reservation system.

`createAppointment(apiDevKey: string, appointment: object): object`

### Parameters:
- apiDevKey: The API developer key of a registered account.
- appointment: This object contains the information for creating an appointment.

Returns: 
- object: This object contains the result of the API call, indicating success or failure, and why.

`updateAppointment(apiDevKey: string, appointmentId: number, appointment: oject): object`

### Parameters:
- apiDevKey: The API developer key of a registered account.
- appointmentId: Unique id assigned by the DB upon creation.
- appointment: This object contains the information for creating an appointment.

Returns:
- object: This object contains the result of the API call, indicating success or failure, and why.

`deleteAppointment(apiDevKey: string, appointmentId: number): object`

### Parameters:
- apiDevKey: The API developer key of a registered account.
- appointmentId: Unique id assigneg by the DB upon creation.

Returns: 
- object: This object contains the result of the API call, indicating success or failure, and why.

`getAppointments(apiDevKey: string): object`

### Parameters:
- apiDevKey: The API developer key of a registered account.

Returns: 
- object: This object contains the result of the API call, indicating success or failure, and a payload.

`getAppointment(apiDevKey: string, appointmentId: number): object`

### Parameters:
- apiDevKey: The API developer key of a registered account.
- appointmentId: Unique ID assigned to appointment at creation time.

Returns: 
- object: This object contains the result of the API call, indicating success or failure, and a payload.