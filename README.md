```markdown
# Online Complaint Management System (OCMS)

A web-based platform built using the **ASP.NET MVC framework** designed to automate, track, and manage user complaints efficiently. This system replaces traditional manual tracking with a transparent, digitized workflow for users and administrators.

## 🛠️ Tech Stack

### Backend
* **Language:** C#
* **Framework:** .NET Framework (MVC Architecture)
* **Validation:** FluentValidation (for strongly-typed, clean business rule validation)

### Frontend
* **Scripting & Asynchronous Calls:** jQuery & AJAX (for dynamic, page-refresh-free user experiences)
* **Styling & Layout:** HTML5 & CSS3

---

## 🚀 Key Features

* **User Authentication & Profiles:** Secure registration and login flows.
* **Dynamic Complaint Filing:** Users can submit detailed complaints with smooth validation errors handled via FluentValidation.
* **Real-time Updates:** AJAX-powered interactions for a seamless UI experience without full page reloads.
* **Admin Dashboard:** Centralized panel for administrators to review, assign, process, and resolve pending complaints.

---

## 🔧 Getting Started

### Prerequisites
* [Visual Studio](https://visualstudio.microsoft.com/) (2019 or later recommended)
* .NET Framework 4.x runtime
* SQL Server

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/fayaz921/Online-Complaint-Managment-System.git](https://github.com/fayaz921/Online-Complaint-Managment-System.git)

```

2. **Open the Project:**
* Launch Visual Studio and open the project solution file (`.sln`).


3. **Database Configuration:**
* Open the `Web.config` file.
* Update the connection string under `<connectionStrings>` to point to your local SQL Server instance.


4. **Restore NuGet Packages:**
* Build the solution to automatically restore dependencies like `FluentValidation` and MVC libraries.


5. **Run the Application:**
* Press `F5` to start the local IIS Express server and launch the application in your browser.
* 
```
