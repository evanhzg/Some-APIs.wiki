### Setting Python Environment

I use a Debian terminal (WSL2)

Installed Python virtual environments dependancy

```bash
apt install python3.10-venv
```

Created and entered a new virtual environment (venv) in my new **sport_tickets-python** folder

```bash
python3 -m venv venv
source venv/bin/activate
```

Installed the dependancies I’ll be using and their pre-requisites : **FastAPI** (Python API library) and **PsycoPG2** (PostgreSQL integration)

```bash
sudo apt update
sudo apt install build-essential libpq-dev python3-dev

pip install fastapi psycopg2
```

### PostgreSQL setup

Using the installation done in the **NodeJS Practice**, added a new database

```sql
CREATE DATABASE ticketing;
```

Granted a user admin privileges (for the FastAPI connection)

```sql
CREATE USER ticket_user WITH PASSWORD 'admin';
GRANT ALL PRIVILEGES ON DATABASE ticketing TO ticket_user;
```

Connect to the database and then add a table **tickets**

```sql
\c ticketing
```

```sql
CREATE TABLE tickets (
    id SERIAL PRIMARY KEY,
    event_name VARCHAR(255) NOT NULL,
    user_id INTEGER NOT NULL,
    amount NUMERIC(10, 2) NOT NULL,
    ticket_date TIMESTAMP NOT NULL,
    is_active BOOLEAN DEFAULT TRUE
);
```

### The API content

Created **[main.py](http://main.py/)** at the root folder (/) & added the imports and set the app to be using FastAPI

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List
import psycopg2
from psycopg2.extras import RealDictCursor

app = FastAPI()
```

Defined the **database connection** through psycopg2

```python
def get_db_connection():
    conn = psycopg2.connect(
        host="localhost",
        database="ticketing",
        user="tickets_user",
        password="admin"
    )
    return conn
```

Created 2 Pydantic Models, one for the ticket and one for it’s creation instance without id (auto-gen)

```python
class Ticket(BaseModel):
    id: int
    event_name: str
    user_id: int
    amount: float
    ticket_date: str

class TicketCreate(BaseModel):
    event_name: str
    user_id: int
    amount: float
    ticket_date: str
```

### CRUD

- GET ALL

```python
@app.get("/tickets", response_model=List[Ticket])
async def read_tickets():
    conn = get_db_connection()
    with conn:
        with conn.cursor(cursor_factory=RealDictCursor) as cursor:
            cursor.execute("SELECT * FROM tickets WHERE is_active = true;")
            tickets = cursor.fetchall()
    return tickets
```

- GET BY ID

```python
@app.get("/tickets/{ticket_id}", response_model=Ticket)
async def read_ticket(ticket_id: int):
    conn = get_db_connection()
    with conn:
        with conn.cursor(cursor_factory=RealDictCursor) as cursor:
            cursor.execute("SELECT * FROM tickets WHERE id = %s AND is_active = true;", (ticket_id,))
            ticket = cursor.fetchone()
            if ticket is None:
                raise HTTPException(status_code=404, detail="Ticket not found")
    return ticket
```

- CREATE

```python
@app.post("/tickets", response_model=Ticket)
async def create_ticket(ticket: TicketCreate):
    conn = get_db_connection()
    with conn:
        with conn.cursor(cursor_factory=RealDictCursor) as cursor:
            cursor.execute(
                "INSERT INTO tickets (event_name, user_id, amount, ticket_date, is_active) VALUES (%s, %s, %s, %s, true) RETURNING *;",
                (ticket.event_name, ticket.user_id, ticket.amount, ticket.ticket_date)
            )
            new_ticket = cursor.fetchone()
    return new_ticket
```

- EDIT BY ID

```python
@app.put("/tickets/{ticket_id}", response_model=Ticket)
async def update_ticket(ticket_id: int, ticket: TicketCreate):
    conn = get_db_connection()
    with conn:
        with conn.cursor(cursor_factory=RealDictCursor) as cursor:
            cursor.execute(
                "UPDATE tickets SET event_name = %s, user_id = %s, amount = %s, ticket_date = %s WHERE id = %s AND is_active = true RETURNING *;",
                (ticket.event_name, ticket.user_id, ticket.amount, ticket.ticket_date, ticket_id)
            )
            updated_ticket = cursor.fetchone()
            if updated_ticket is None:
                raise HTTPException(status_code=404, detail="Ticket not found")
    return updated_ticket
```

- SOFT-DELETE

```python
@app.delete("/tickets/{ticket_id}", status_code=204)
async def delete_ticket(ticket_id: int):
    conn = get_db_connection()
    with conn:
        with conn.cursor() as cursor:
            cursor.execute("UPDATE tickets SET is_active = false WHERE id = %s;", (ticket_id,))
            if cursor.rowcount == 0:
                raise HTTPException(status_code=404, detail="Ticket not found")
```

### Running the app

Now, install Uvicorn (check that the terminal is well in the venv before doing so)

```bash
pip install uvicorn
```

Run the app (--reload for hot module refresh, whenever changes happen it will apply instantly)

```bash
uvicorn main:app --reload
```

Now, head to [[**](http://localhost:8000/docs)http://localhost:8000/docs**](http://localhost:8000/docs) to get the Swagger documentation !