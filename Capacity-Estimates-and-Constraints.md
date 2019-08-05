The reservation service will be read heavy, since clients will be requesting reservations to check availability, as well as to inspect the reservations for their day, and also if a client wants to implement a messaging system for pre-appointment reminders, post-appointment surveys, etc.
Whereas the appointment will generally be written one time, and maybe updated on occasion.

### It would be safe to assume there will be a 5-1 ratio of reads to writes.
1. User visits clients app, where all the appointments are fetched to fill out the calendar   - read
2. User decides to book an appointment on the clients app                                     - write
3. Clients app fetches current days appointments every morning and sends them each a reminder - read
4. User has something come up and has to update appointment for next day                      - write
5. Next day the app fetches today's reservations and sends out confirmations                  - read
6. User forgets what time his appointment is at and logs into app to check                    - read
7. Clients app has ability to send post appointment survey to users                           - read

### Traffic Estimates:
To figure out the traffic estimate, we need to estimate the maximum number of reservations that can be booked per day.
Usually, the shortest appointment block tends to be 15 mins. So, 24 hours divided by 15 minutes is 96. 
So one client has the ability to book 96 appointments per day, assuming they require no time for anything else.

### Storage Estimates:

### Bandwidth Estimates:

### Memory Estimates:

### High Level Estimates:
