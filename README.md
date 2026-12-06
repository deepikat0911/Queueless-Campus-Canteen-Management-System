# 🍽️ QueueLess – Campus Canteen Management System

### A Smart Digital Food Ordering and Canteen Management Platform

<p align="center">
  <b>Order Smart • Skip Queues • Save Time</b>
</p>

## 🌐 Live Website

**Visit QueueLess:** https://YOUR-LIVE-WEBSITE-LINK.vercel.app

> Replace the placeholder above with your actual deployed Vercel URL.

## 📌 About the Project

QueueLess is a full-stack web-based Campus Canteen Management System designed to modernize traditional college canteen operations. It allows students to explore food menus, place orders online, and track order status without waiting in long queues.

The system also provides an admin and kitchen management interface to manage food items and process customer orders efficiently.

## 🎯 Project Objectives

- Reduce waiting time and long queues in college canteens.
- Make food ordering simple and convenient.
- Digitize traditional canteen operations.
- Provide efficient order and menu management.
- Maintain food and order information in a database.

## ✨ Features

### 👨‍🎓 Student / Customer
- Browse food menus and categories.
- View food details and prices.
- Add and remove items from cart.
- Place food orders.
- Select pickup slots.
- Track order status.
- View order history.

### 👨‍🍳 Admin / Kitchen Dashboard
- View incoming orders.
- Manage food menu items.
- Update food availability.
- Process and update order statuses.
- Monitor canteen orders.

### 🗄️ Database
- PostgreSQL database integration.
- Store menu information.
- Maintain order records.
- Store individual order items.
- Manage data through structured database tables.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Frontend structure |
| CSS3 | Styling and design |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | Backend API |
| PostgreSQL | Database |
| pgAdmin 4 | Database management |
| Git & GitHub | Version control |
| Vercel | Deployment |

## 📂 Project Structure

```text
QueueLess-Complete/
│
├── public/
│   ├── index.html
│   ├── script.js
│   ├── style.css
│   ├── admin.html
│   ├── admin.js
│   └── config.js
│
├── api/
│   └── index.js
│
├── database/
│   └── schema.sql
│
├── docs/
│   ├── INSTALLATION.md
│   ├── DEPLOYMENT-VERCEL.md
│   └── API-DOCUMENTATION.md
│
├── server.js
├── package.json
├── package-lock.json
├── vercel.json
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd QueueLess-Complete
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=5000
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/queueless
DB_SSL=false
```

Replace `YOUR_PASSWORD` with your PostgreSQL password.

### 5. Database Setup

1. Open pgAdmin 4.
2. Create a database named `queueless`.
3. Open the Query Tool.
4. Execute `database/schema.sql`.
5. Verify the database tables.

### 6. Run the Application

```bash
npm run dev
```

Open the application at:

`http://localhost:5000`

## ☁️ Deployment

The application can be deployed using Vercel with a hosted PostgreSQL database.

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Create a cloud PostgreSQL database.
4. Configure the `DATABASE_URL` and `DB_SSL=true` environment variables in Vercel.
5. Redeploy the application.
6. Test the deployed website and database connection.

## 🔐 Security

- Store database credentials in environment variables.
- Never upload `.env` to GitHub.
- Keep sensitive keys private.
- Use proper authentication and authorization before production use.

## 🚀 Future Enhancements

- Secure student registration and login.
- Real online payment gateway.
- QR-code-based food pickup.
- Food ratings and reviews.
- Real-time order notifications.
- Inventory and stock management.
- Advanced sales analytics.

## 🎓 Expected Outcome

QueueLess aims to transform the traditional campus canteen into a smart digital food ordering environment, improving convenience for students and making order management easier for canteen administrators.

## 👩‍💻 Developer

**Deepika T**

B.E. Computer Science and Engineering

- GitHub: https://github.com/deepikat0911
- LinkedIn: https://www.linkedin.com/in/deepika-t-283439381

---

**Project:** QueueLess – Campus Canteen Management System  
**Project Type:** Full-Stack Web Application  
**Domain:** Web Development  
**Database:** PostgreSQL
