# restaurant_website

file structure

```js
restaurant-website
|
|-client/              # customer-facing
|   |
|   |-index.html
|   |-menu.html
|   |-reservations.html
|   |-oders.html
|   |-contact.html
|   |-login.html
|   |- regester.html
|   |
|   |--css/
|   |   |-style.css
|   |   |-responsive.css
|   |
|   |---js/   
|   |    |-app.js
|   |    |-menu.js
|   |    |-cart.js
|   |    |-auth.js
|   |
|   |-----images/
|
|--staff/                      #staff dashboard
|      |--dashboard.html
|      |--orders.html
|      |--reservation.html
|      |--menu-management.html
|      |--inventory.html
|      |--employees.html
|      |-- reports.html
|
├── server/                     # backend
│   ├── main.go
│   │
│   ├── routes/
│   │   ├── auth.go
│   │   ├── customers.go
│   │   ├── employees.go
│   │   ├── menu.go
│   │   ├── orders.go
│   │   ├── reservations.go
│   │   └── payments.go
│   │
│   ├── handlers/
│   │   ├── auth.go
│   │   ├── customer.go
│   │   ├── employee.go
│   │   ├── menu.go
│   │   ├── order.go
│   │   ├── reservation.go
│   │   └── payment.go
│   │
│   ├── models/
│   │   ├── customer.go
│   │   ├── employee.go
│   │   ├── menu.go
│   │   ├── order.go
│   │   ├── reservation.go
│   │   └── payment.go
│   │
│   ├── middleware/
│   │   ├── auth.go
│   │   ├── cors.go
│   │   └── logger.go
│   │
│   └── database/
│       ├── db.go
│       └── schema.sql
│
├── uploads/
│
├── .env
├── go.mod
├── go.sum
└── README.md
```