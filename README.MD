# Store Management Application

A comprehensive store management system built with .NET using Windows Forms and Repository Pattern architecture.

## 📋 Project Overview

This desktop application provides complete store management functionality including product management, employee administration, transaction processing, user management, and access control system.

## 🏗️ Project Architecture

The project is organized using Separation of Concerns principle and includes the following layers:

### 📁 Store-Models
Data models for the application:
- **Category.cs** - Product categories
- **ContactInfo.cs** - Contact information
- **Employee.cs** - Employee management
- **LoginHistory.cs** - Login history tracking
- **Permission.cs** - Access permissions
- **Product.cs** - Product catalog
- **Role.cs** - User roles
- **Transaction.cs** - Sales transactions
- **User.cs** - User accounts

### 📁 Store-Repositories
Data Access Layer (Repository Pattern):
- **CategoryRepository.cs** - Category data operations
- **ContactInfoRepository.cs** - Contact management
- **EmployeeRepository.cs** - Employee data handling
- **LoginHistoryRepository.cs** - Login tracking
- **PermissionRepository.cs** - Permission management
- **ProductRepository.cs** - Product data operations
- **RoleRepository.cs** - Role management
- **TransactionRepository.cs** - Transaction processing
- **UserRepository.cs** - User data management
- **RepositoryBase.cs** - Base repository class
- **ServiceRepositoryBase.cs** - Service repository base class

### 📁 Store-Services
Business Logic Layer:
- **CategoryService.cs** - Category business logic
- **CurrentUser.cs** - Current user session management
- **EmployeeService.cs** - Employee business operations
- **LoginHistoryService.cs** - Login history service
- **PermissionService.cs** - Permission management service
- **ProductService.cs** - Product business logic
- **RoleService.cs** - Role management service
- **ServiceBase.cs** - Base service class
- **TransactionService.cs** - Transaction business logic
- **UserService.cs** - User management service

### 📁 Store-Tests
Unit Testing Suite:
- **Attributes** - Testing attributes
- **RepositoriesUnitTests** - Repository layer tests
- **TestCaseOrders** - Test execution ordering
- **UnitTestBase.cs** - Base class for unit tests

### 📁 Interfaces
Abstraction interfaces:
- **IListForm.cs** - Interface for list forms

### 📁 DialogForms
Edit/Create dialog windows:
- **CategoryForm.cs** - Category management dialog
- **EmployeeForm.cs** - Employee management dialog
- **PermissionForm.cs** - Permission management dialog
- **ProductForm.cs** - Product management dialog
- **RoleForm.cs** - Role management dialog
- **TransactionForm.cs** - Transaction dialog
- **UserForm.cs** - User management dialog

### 📁 ListForms
Data display and listing forms:
- **CategoriesForm.cs** - Categories listing
- **EmployeesForm.cs** - Employees listing
- **PermissionsForm.cs** - Permissions listing
- **ProductsForm.cs** - Products catalog
- **RolesForm.cs** - Roles listing
- **TransactionForm.cs** - Transactions listing
- **UsersForm.cs** - Users listing

### 📁 Main Forms
- **LoginForm.cs** - User authentication form
- **MainForm.cs** - Main application window
- **Program.cs** - Application entry point

### 📁 Resources
Application resources:
- **Icons** - add_icon.png, delete_icon.png, edit_icon.png, list_icon.png, search_icon.png
- **Configuration** - appsettings.json

### 📁 Database
- **SqlDatabase.cs** - SQL database operations

## 🛠️ Technologies

- **.NET 5.0** - Core framework
- **Windows Forms** - User interface
- **SQL Server** - Database engine
- **Repository Pattern** - Data access pattern
- **Service Layer** - Business logic layer
- **Unit Testing** - Automated testing

## 🚀 Features

### Core Modules:
1. **Product Management** - Add, edit, delete products and categories
2. **Employee Management** - Staff administration and data management
3. **Authentication System** - User login with role-based access
4. **Permission Management** - Access rights and role configuration
5. **Transaction Processing** - Sales tracking and operations
6. **Login History** - User activity logging

### Key Features:
- 🔐 Role-based access control system
- 📊 Transaction tracking and reporting
- 🔍 Search and filtering capabilities
- 📝 User activity auditing
- 🎨 Intuitive user interface

## 🔧 Installation & Setup

1. Ensure .NET 8.0 SDK is installed
2. Clone the repository
3. Configure database connection string in `appsettings.json`
4. Restore packages: `dotnet restore`
5. Run the application: `dotnet run`

## 🗄️ Database

The application uses SQL Server. Make sure:
- SQL Server is installed and running
- Connection string is configured in the configuration file
- Database is created with necessary tables

## 🧪 Testing

The project includes unit tests for repository and service functionality.

Run tests:
```bash
dotnet test
```

## 📁 Project Structure

```
Store-App/
├── Database/           # Database operations
├── DialogForms/        # Edit/Create dialogs
├── Interfaces/         # Abstraction interfaces
├── ListForms/          # Data listing forms
├── Resources/          # Resources (icons, settings)
├── Store-Models/       # Data models
├── Store-Repositories/ # Data access layer
├── Store-Services/     # Business logic layer
├── Store-Tests/        # Unit tests
├── LoginForm.cs        # Authentication form
├── MainForm.cs         # Main application window
└── Program.cs          # Application entry point
```

## 👥 User Roles

- **Administrator** - Full access to all features
- **Manager** - Product and employee management
- **Cashier** - Transaction processing
- **Viewer** - Read-only access

## 🔒 Security

- User authentication
- Role-based authorization system
- User activity logging
- Secure password storage

## 📞 Support

If you encounter issues:
1. Check application logs
2. Verify database configuration
3. Ensure proper user permissions

---

**Version:** 1.0  
**Platform:** Windows  
**Requirements:** .NET 8.0, SQL Server