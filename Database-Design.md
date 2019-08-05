So, our requirements can help us determine our database design:
- We need to store over a million records.
- Each object we store is small (around 1K).
- There are no relationships between records—other than storing which client created the reservation.
- Our service is read-heavy.

### Database Schema:
We will only need one table for our reservation system.

### What kind of database should we use?
Since we are storing over one million rows, and with one table we know there will be no relationships between our data, we can plan on using a NoSQL database, such as MongoDB or CassandraDB.

