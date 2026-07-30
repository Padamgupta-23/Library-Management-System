# 📚 Library Management System (ProductAdmin)

Welcome to the **Library Management System**, a comprehensive, elegantly designed web application built to streamline the operations of modern libraries. From managing books and publications to handling student registrations and borrow records, this platform offers a seamless experience for library administrators.

---

## 🏗️ Architecture & Tech Stack

This project is built using modern Microsoft technologies, focusing on performance, security, and cross-platform compatibility.

### Backend
- **Framework:** ASP.NET Core MVC (Model-View-Controller architecture)
- **Runtime:** .NET 10.0
- **Language:** C#
- **Authentication:** Cookie-based Authentication (`Microsoft.AspNetCore.Authentication.Cookies`)

### Database & Data Access
- **Database:** SQLite (Lightweight, local, serverless database storing all data in `Library.db`)
- **ORM:** Entity Framework (EF) Core
- **Migrations:** EF Core Code-First Migrations

### Frontend (UI/UX)
- **HTML/CSS:** HTML5, CSS3
- **Framework:** Bootstrap v5.3 (Utilizing native Dark Theme)
- **Custom Styling:** Extensive custom CSS overrides (`site.css`) providing a bespoke **Premium Midnight Dark Theme**.
- **Typography:** Google Fonts (Inter)
- **Icons:** Bootstrap Icons (`bootstrap-icons`)

---

## ⚙️ How It Works (Application Flow)

The application operates as a centralized administration portal. Here is the general workflow:

1. **Authentication:** The application is secured. To access the dashboard and management features, a librarian/admin must log in using the secure credentials.
2. **Dashboard Analytics:** Upon logging in, the admin lands on the main dashboard, which aggregates real-time data: total books, total registered students, currently borrowed books, and library "health" metrics.
3. **Inventory Management (Books & Publications):** Admins can add new books to the system, categorizing them by title, author, ISBN, and publication dates.
4. **Member Management (Students):** Admins can register new students, update their contact information, and view their individual borrowing histories.
5. **Borrowing & Returns:** When a student wants to check out a book, the admin selects the book from the inventory, assigns it to the student, and the system automatically marks it as "Borrowed". When the student brings it back, the admin clicks "Return," and the book's status reverts to "Available."

---

## 🔐 Admin Login Credentials

To access the system, please use the following seeded administrator credentials:

- **Email:** `admin@library.com`
- **Password:** `Admin@123`

*(Note: The password is securely hashed in the `appsettings.json` file. These are the default testing credentials.)*

---

## 🚀 Getting Started & How to Use It

Follow these simple steps to set up and run the project locally on your machine.

### Prerequisites

1. **Visual Studio 2022** (or a newer preview version supporting .NET 10).
2. **.NET 10.0 SDK** (The project is configured via `global.json` to require version `10.0.302`).

### Step-by-Step Setup

1. **Open the Project:**
   Navigate to the project folder (`ProductAdmin`) and double-click the `ProductAdmin.csproj` (or `.sln`) file to open it in Visual Studio.

2. **Restore Dependencies:**
   Upon opening, Visual Studio will automatically restore the necessary NuGet packages (such as Entity Framework Core and SQLite packages). 

3. **Database Verification (Optional):**
   The project already includes a pre-configured `Library.db` file with seed data. However, if you ever need to recreate or update the database schema, open the **Package Manager Console** (`Tools > NuGet Package Manager > Package Manager Console`) and run:
   ```powershell
   Update-Database
   ```

4. **Run the Application:**
   Press the **`F5`** key on your keyboard or click the green **Play** button at the top toolbar in Visual Studio. The application will compile, start a local server, and launch automatically in your default web browser.

### Using the Application

1. **Log In:** When the browser opens, you will be prompted to log in. Enter the Admin Credentials provided above.
2. **Navigate the Dashboard:** Use the top navigation bar to jump between `Books`, `Students`, `Borrowing`, and `Publications`.
3. **Add a Book:** Go to the `Books` tab, click **Add New Book**, fill out the details, and hit save.
4. **Register a Student:** Go to the `Students` tab, click **Add New Student**, and provide their name and contact info.
5. **Issue a Book:** From the `Books` list, find an "Available" book, click the **Borrow** action button, and select the student who is checking it out.

---

## 🎨 UI/UX Highlights

This application moves beyond basic, out-of-the-box layouts to provide a truly premium administrative experience:
- **Responsive Layout:** Perfectly scales from desktop monitors down to mobile devices and tablets.
- **Midnight Dark Theme:** Overrides standard Bootstrap styling with custom CSS (`wwwroot/css/site.css`) to provide a rich, immersive dark environment with slate backgrounds, indigo accents, and crisp white typography.
- **Accessibility & Feedback:** High-contrast text colors, clear visual hierarchy, and dynamic alert messages ensure the platform is highly usable and communicative.
