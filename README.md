# Bank Management System

**Author:** Isha Nakrani (202303103510023)
**Project Type:** Blazor Server Application  
**Framework:** .NET 6.0 (Blazor Server)  
**Database:** Entity Framework Core with SQL Server/SQLite  

## Description

The Bank Management System is a web-based application built using Blazor Server for managing bank accounts and transactions. It provides a user-friendly interface for account registration, deposits, withdrawals, and fund transfers. The application is designed for simplicity and ease of use, with a focus on core banking functionalities.

This project demonstrates the use of Blazor components, Entity Framework for data persistence, and modern web development practices in .NET.

## Features

- **Account Registration**: Create new bank accounts with details like name, surname, age, date of birth, occupation, and initial balance.
- **Deposit Funds**: Add money to an existing account.
- **Withdraw Funds**: Remove money from an account (with balance checks).
- **Transfer Funds**: Transfer money between accounts.
- **Account Verification**: Verify account existence and details.
- **Admin Panel**: Administrative functionalities for managing the system (accessible via AdminPage.razor).
- **Responsive UI**: Bootstrap-based interface for a clean and responsive design.

## Prerequisites

Before running the application, ensure you have the following installed:

- **.NET SDK**: Version 6.0 or later. Download from [Microsoft .NET](https://dotnet.microsoft.com/download).
- **Database**: SQL Server (Express or full) or SQLite. The app uses Entity Framework Core, so configure the connection string accordingly.
- **Visual Studio or VS Code**: For development and debugging (optional but recommended).
- **Git**: For cloning the repository.

## Installation and Setup

1. **Clone the Repository**:
   ```
   git clone https://github.com/NakraniIsha/dotnet_project.git
   cd BankManagementSystem
   ```

2. **Restore Dependencies**:
   ```
   dotnet restore
   ```

3. **Configure Database**:
   - Open `appsettings.json` in the `BankManagementSystem` folder.
   - Update the connection string under `ConnectionStrings` to point to your database (e.g., SQL Server or SQLite).
     Example for SQL Server:
     ```
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost;Database=BankDB;Trusted_Connection=True;"
     }
     ```
     For SQLite:
     ```
     "ConnectionStrings": {
       "DefaultConnection": "Data Source=bank.db;"
     }
     ```

4. **Run Database Migrations** (if using EF Core):
   ```
   dotnet ef database update
   ```
   (Ensure Entity Framework CLI is installed: `dotnet tool install --global dotnet-ef`)

5. **Build the Application**:
   ```
   dotnet build
   ```

6. **Run the Application**:
   ```
   dotnet run
   ```
   The application will start on `https://localhost:5001` (or `http://localhost:5000` for HTTP).

## Usage

1. **Access the Application**:
   - Open your browser and navigate to `https://localhost:5001` (or the URL shown in the console).

2. **Register a New Account**:
   - Go to `/register`.
   - Fill in the form with account details (Account Type, Name, Surname, Age, Date of Birth, Occupation, Initial Balance).
   - Click "Create Account". The account ID will be displayed upon success.

3. **Perform Transactions**:
   - On the main page (`/`), enter an Account ID and verify it.
   - Use the Deposit, Withdraw, or Transfer sections as needed.
   - Transfers require specifying a recipient account ID.

4. **Admin Panel**:
   - Navigate to `/admin` (assuming AdminPage.razor is configured).
   - Use admin credentials to access system management features. The default admin password is `admin123`.

## Project Structure

- **BankManagementSystem/**: Main project folder.
  - **Pages/**: Razor pages (Index.razor, Register.razor, AdminPage.razor).
  - **Data/**: Models and services (Account.cs, Register.cs, AppDbContext.cs, RegisterService.cs, BankingFunctions.cs, AdminService.cs).
  - **wwwroot/**: Static files (CSS, JS, images).
  - **Program.cs**: Application entry point.
  - **appsettings.json**: Configuration file.
  - **BankManagementSystem.csproj**: Project file.

- **BankManagementSystem.sln**: Solution file.

## Technologies Used

- **Blazor Server**: For building interactive web UIs.
- **Entity Framework Core**: ORM for database operations.
- **Bootstrap**: CSS framework for styling.
- **C#**: Programming language.
- **SQL Server/SQLite**: Database options.

## Contributing

Contributions are welcome! If you'd like to improve the project:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/new-feature`).
3. Commit your changes (`git commit -am 'Add new feature'`).
4. Push to the branch (`git push origin feature/new-feature`).
5. Create a Pull Request.

For major changes, please open an issue first to discuss. Contact the author, Isha Nakrani, for any questions.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Contact

- **Author**: Isha Nakrani (202303103510023)
- **Email**: 23amtics023@gmail.com
- **GitHub**: https://github.com/NakraniIsha/dotnet_project.git

---

Thank you for using the Bank Management System! If you encounter any issues, please report them via GitHub Issues.
