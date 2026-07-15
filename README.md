# Bookstore Management System

A full-stack web application for managing an online bookstore — built with ASP.NET Core MVC, Entity Framework Core, and SQL Server. It covers the core workflow of a real bookstore: browsing and searching books, managing stock, handling a shopping cart, placing orders, and an admin side for managing inventory and viewing sales reports.

## Features

- **User authentication** — registration and login via ASP.NET Core Identity, with role-based access (Admin vs. regular user)
- **Book catalog** — browse books by genre, search, and view book details
- **Shopping cart** — add/remove books, adjust quantities, view running total
- **Order placement & history** — checkout flow and a per-user order history page
- **Admin panel**:
  - Manage books and genres (create/edit/delete)
  - Stock management — track and update inventory levels
  - Sales reports
- **Seeded data** — on first run, the app automatically creates an admin account and a starter set of books/genres, so it's ready to explore immediately

## Tech Stack

- **Backend:** ASP.NET Core MVC (.NET 9)
- **Data access:** Entity Framework Core (Code-First, with migrations)
- **Database:** SQL Server
- **Auth:** ASP.NET Core Identity
- **Frontend:** Razor Views, Bootstrap

## Project Structure

```
BookShoppingCartMvcUI/
├── Controllers/       # Book, Cart, Genre, Stock, UserOrder, AdminOperations, Reports
├── Models/             # Book, Genre, Order, OrderDetail, CartDetail, Stock, ShoppingCart
├── Data/               # DbContext + DbSeeder (seeds admin user & sample catalog)
├── Repositories/        # Data access layer
├── Views/              # Razor views per controller
└── appsettings.json     # App configuration (DB connection string)
```

## Getting Started

### Prerequisites
- [.NET 9 SDK](https://dotnet.microsoft.com/download)
- SQL Server (Express edition works fine) — [download here](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- Visual Studio 2022+ or VS Code

### Setup

1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/bookstore-management-system.git
   ```
2. Update the connection string in `BookShoppingCartMvcUI/appsettings.json` to point at your local SQL Server instance:
   ```json
   "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=BookShoppingCartMvc;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
   ```
3. Run the app — migrations apply automatically and the database is seeded on startup:
   ```bash
   cd BookShoppingCartMvcUI
   dotnet restore
   dotnet run
   ```
4. Log in with the seeded admin account:
   - **Email:** `admin@gmail.com`
   - **Password:** `Admin@123`

## Notes

- This project was built as a learning exercise to practice full-stack development with ASP.NET Core MVC, EF Core, and Identity — covering CRUD operations, authentication, relational data modeling, and a real-world e-commerce workflow end to end.
- Regular (non-admin) user registration requires email confirmation by default; no email provider is configured out of the box, so this would need to be wired up (e.g. SMTP or a service like SendGrid) for that flow to work beyond the seeded admin account.
