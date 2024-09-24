## 1. PostgreSQL setup

Opened a terminal (**Debian/WSL2**) & installed and started **PostgreSQL**

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib

****sudo service postgresql start
```

For temporary issues fixes, set my User folder **permissions** open

```bash
sudo chmod 755 /home/evan
```

Then accessed the **PostgreSQL shell**

```bash
sudo -u postgres psql
```

Went on to create the **payment_db** along with an **admin user.**

The previous setup was useful to setup the basis for the following APIs that will also use PostgreSQL

```sql
CREATE DATABASE payment_db;
CREATE USER payment_user WITH PASSWORD 'admin';
GRANT ALL PRIVILEGES ON DATABASE payment_db TO payment_user;
```

Switched to the db and **added the table** for payments

```sql
\c payment_db
```

```sql
CREATE TABLE payments (
  id SERIAL PRIMARY KEY,
  user_id INTEGER NOT NULL,
  amount NUMERIC(10, 2) NOT NULL,
  currency VARCHAR(3) NOT NULL,
  payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  is_active BOOLEAN NOT NULL DEFAULT true
);
```

The PostgreSQL database and table are set, now we will only need to set the routes, the CRUD and comply with RESTful rules as we go

---

## 2. NodeJS & Express

### Default Node practice

After creating the project folder *payment-nodejs*, I just set-up the **basic package file**

```bash
npm init -y
npm install express
```

and set the scripts to **“dev”: “node app.js”**

To have our API use PostgreSQL, we got to import it’s client dependancy

```bash
npm install pg
```

Set the database.js file to import the necessary postgre data and exported the module to make it usable elsewhere

```jsx
const { Pool } = require('pg');
const pool = new Pool({
	user: 'payment_user',
	host: 'localhost',
	database: 'payment_db',
	password: 'admin',
	port: 5432,
});

module.exports = pool;
```

Added app.js and set the imports and initialized the app as an Express App

```jsx
const express = require('express');
const pool = require('./database');

const app = express();

app.listen(3000, () => {
	console.log('Server is running on port 3000');
});
```

---

### Set-up Swagger-UI to document and visualize the calls in a frontend

Installed the dependancies

```bash
npm install swagger-ui-express swagger-jsdoc
```

Created swagger.js, containing all the swagger-jsdoc data to generate the documentation and swagger-express to return it to a good looking UI

```jsx
const swaggerJsdoc = require('swagger-jsdoc');
const swaggerUi = require('swagger-ui-express');

const swaggerDefinition = {
	openapi: '3.0.0',
	info: {
		title: 'Payment API',
		version: '1.0.0',
		description: 'Basic documentation UI for the Payment API',
	},
	servers: [
		{
			url: 'http://localhost:3000',
		},
	],
};

const options = {
	swaggerDefinition,
	apis: ['./app.js'],
};

const swaggerSpec = swaggerJsdoc(options);

module.exports = (app) => {
	app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerSpec));
};
```

Updated app.js to have swagger imported and used

```jsx
const swagger = require('./swagger');

const app = express(); // was already there

swagger(app);
```

---

### CRUD

Set the 5 default routes (in **app.js**) :

- GET ALL

```jsx
app.get('/payments', async (req, res) => {
	try {
		const result = await pool.query('SELECT * FROM payments');
		if (result.rows.length === 0) {
			return res.status(204).send();
		}
		res.status(200).json(result.rows);
	} catch (err) {
		console.error(err);
		res.status(500).send('Internal Server Error');
	}
});
```

- GET BY ID

```jsx
app.get('/payments/:id', async (req, res) => {
	const { id } = req.params;
	try {
		const result = await pool.query(
			'SELECT * FROM payments WHERE id = $1 AND is_active = true',
			[id]
		);
		if (result.rows.length === 0) {
			return res.status(404).send('Payment not found');
		}
		res.status(200).json(result.rows[0]);
	} catch (err) {
		console.error(err);
		res.status(500).send('Internal Server Error');
	}
});
```

- CREATE

```jsx
app.post('/payments', async (req, res) => {
	const { user_id, amount, currency, payment_date } = req.body;
	try {
		const result = await pool.query(
			'INSERT INTO payments (user_id, amount, currency, payment_date, is_active) VALUES ($1, $2, $3, $4, true) RETURNING *',
			[user_id, amount, currency, payment_date]
		);
		res.status(201).json(result.rows[0]);
	} catch (err) {
		console.error(err);
		res.status(400).send('Invalid input');
	}
});
```

- EDIT

```jsx
app.put('/payments/:id', async (req, res) => {
	const { id } = req.params;
	const { user_id, amount, currency, payment_date } = req.body;
	try {
		const result = await pool.query(
			'UPDATE payments SET user_id = $1, amount = $2, currency = $3, payment_date = $4 WHERE id = $5 AND is_active = true RETURNING *',
			[user_id, amount, currency, payment_date, id]
		);
		if (result.rows.length === 0) {
			return res.status(404).send('Payment not found');
		}
		res.status(200).json(result.rows[0]);
	} catch (err) {
		console.error(err);
		res.status(400).send('Invalid input');
	}
});
```

- (SOFT) DELETE

```jsx
app.delete('/payments/:id', async (req, res) => {
	const { id } = req.params;
	try {
		const result = await pool.query(
			'UPDATE payments SET is_active = false WHERE id = $1 RETURNING *',
			[id]
		);
		if (result.rows.length === 0) {
			return res.status(404).send('Payment not found');
		}
		res.status(204).send();
	} catch (err) {
		console.error(err);
		res.status(500).send('Internal Server Error');
	}
});
```

---

I finished the API by adding the **Swagger Data** for each protocol, just before their respective function

```jsx
// GET ALL

/**
 * @swagger
 * /payments:
 *   get:
 *     summary: Get all payments
 *     responses:
 *       200:
 *         description: Successfully retrieved payments
 *         content:
 *           application/json:
 *             schema:
 *               type: array
 *               items:
 *                 type: object
 *                 properties:
 *                   id:
 *                     type: integer
 *                   user_id:
 *                     type: integer
 *                   amount:
 *                     type: number
 *                   currency:
 *                     type: string
 *                   payment_date:
 *                     type: string
 *                     format: date-time
 */
```

```jsx

// GET BY ID

/**
 * @swagger
 * /payments/{id}:
 *   get:
 *     summary: Get a payment by ID
 *     parameters:
 *       - name: id
 *         in: path
 *         required: true
 *         description: ID of the payment to retrieve
 *         schema:
 *           type: integer
 *     responses:
 *       200:
 *         description: Successfully retrieved payment
 *         content:
 *           application/json:
 *             schema:
 *               type: object
 *               properties:
 *                 id:
 *                   type: integer
 *                 user_id:
 *                   type: integer
 *                 amount:
 *                   type: number
 *                 currency:
 *                   type: string
 *                 payment_date:
 *                   type: string
 *                   format: date-time
 *       404:
 *         description: Payment not found
 */
```

```jsx
// CREATE

/**
 * @swagger
 * /payments:
 *   post:
 *     summary: Add a new payment
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             type: object
 *             properties:
 *               user_id:
 *                 type: integer
 *               amount:
 *                 type: number
 *               currency:
 *                 type: string
 *               payment_date:
 *                 type: string
 *                 format: date-time
 *     responses:
 *       201:
 *         description: Successfully created payment
 *       400:
 *         description: Invalid input
 */
```

```jsx
// EDIT BY ID

/[**](http://localhost:3000/)
 * @swagger
 * /payments/{id}:
 *   put:
 *     summary: Edit an existing payment
 *     parameters:
 *       - name: id
 *         in: path
 *         required: true
 *         description: ID of the payment to update
 *         schema:
 *           type: integer
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             type: object
 *             properties:
 *               user_id:
 *                 type: integer
 *               amount:
 *                 type: number
 *               currency:
 *                 type: string
 *               payment_date:
 *                 type: string
 *                 format: date-time
 *     responses:
 *       200:
 *         description: Successfully updated payment
 *       404:
 *         description: Payment not found
 */
```

```jsx
// SOFT-DELETE

/**
 * @swagger
 * /payments/{id}:
 *   delete:
 *     summary: Soft delete a payment by ID
 *     parameters:
 *       - name: id
 *         in: path
 *         required: true
 *         description: ID of the payment to delete
 *         schema:
 *           type: integer
 *     responses:
 *       204:
 *         description: Successfully deleted payment
 *       404:
 *         description: Payment not found
 */
```

---

```bash
npm run dev
```

Go to [**http://localhost:3000/](http://localhost:3000)/api-docs** and you’ll have access to the whole Swagger documentation !