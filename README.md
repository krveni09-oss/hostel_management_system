# Hostel Management System (HMS)

A complete, high-fidelity Hostel Management System featuring a **Java Swing Desktop Application** for administration staff and a **JSP/Servlet Web Portal** for student self-service. Both modules share a robust **JDBC DAO Layer** utilizing transactional integrity.

---

## 🛠 Tech Stack & Requirements

*   **Java JDK**: Version 8 or above (fully compatible with your local JDK `1.8.0_171`)
*   **Database**: MySQL Server 5.7+ or 8.0+
*   **Web Server**: Apache Tomcat 9+
*   **IDE**: Eclipse IDE or IntelliJ IDEA
*   **Build Tool**: Maven (Standard dynamic folder layout structure)

---

## 📂 Project Structure

```
hostel_management/
├── database/
│   └── schema.sql                # SQL initialization scripts and mock data
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── hostel/
│       │           ├── model/    # Shared Domain Entities
│       │           ├── util/     # Connection utilities (DBConnection.java)
│       │           ├── dao/      # Shared JDBC Database Access Objects
│       │           ├── admin/    # Swing Admin UI Views & Cards
│       │           └── servlet/  # MVC Servlet Web Controllers
│       ├── resources/
│       │   └── db.properties     # Central database credentials configurations
│       └── webwebapp/            # Web assets (JSP pages, CSS styling, Icons)
├── pom.xml                       # Maven build descriptor
└── README.md                     # Installation & Launch Guide (This file)
```

---

## 🚀 Installation & Configuration Steps

### Step 1: Database Setup
1. Open your MySQL Command Line Client or any tool (e.g. MySQL Workbench, phpMyAdmin).
2. Connect to your database server.
3. Import and execute the SQL script located in `database/schema.sql`.
   ```sql
   SOURCE c:/Users/DELL/OneDrive/hostel_management/database/schema.sql;
   ```
   *This automatically creates the database `hostel_db` and pre-populates rooms, admins, students, fee payment logs, complaints, and visitor checklists.*

### Step 2: Database Configuration
1. Open the file `src/main/resources/db.properties`.
2. Update the database URL, username, and password parameters to match your local MySQL configuration:
   ```properties
   db.url=jdbc:mysql://localhost:3306/hostel_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
   db.username=YOUR_MYSQL_USERNAME
   db.password=YOUR_MYSQL_PASSWORD
   ```

### Step 3: Importing into IDEs

#### For IntelliJ IDEA:
1. Open IntelliJ, select **File -> Open**.
2. Select the `hostel_management` directory (which contains the `pom.xml` file) and click **OK**.
3. Import it as a **Maven Project**. The IDE will automatically resolve all dependencies.

#### For Eclipse IDE:
1. Open Eclipse, select **File -> Import...**
2. Choose **Existing Maven Projects** (under the Maven folder) and click **Next**.
3. Browse and select the `hostel_management` root directory and click **Finish**.

---

## 🖥 Launching Module 1: Admin Desktop Application (Java Swing)

The Swing Admin Desktop Application can be launched directly from your IDE or compiled using Java.

### Option A: From your IDE
1. Navigate to the class `com.hostel.admin.LoginFrame`.
2. Right-click and choose **Run 'LoginFrame.main()'**.
3. Log in with the preloaded administrator credentials:
    *   **Username**: `admin`
    *   **Password**: `admin123`
    *(Alternatively, use manager credentials: username `hostel_manager`, password `manager123`)*

### Option B: Command Line (Compilation Check)
You can compile and run all classes from the root directory:
```bash
# Compilation
javac -cp "lib/*" -d target/classes src/main/java/com/hostel/model/*.java src/main/java/com/hostel/util/*.java src/main/java/com/hostel/dao/*.java src/main/java/com/hostel/admin/*.java

# Execution
java -cp "target/classes;lib/mysql-connector-java-8.0.28.jar" com.hostel.admin.LoginFrame
```

---

## 🌐 Launching Modules 2 & 3: Student Web Portal (Tomcat Deployment)

To deploy the Student Web Interface on Apache Tomcat:

1.  **Configure Tomcat Server** inside your IDE (Eclipse Server tab or IntelliJ Run/Debug Configurations).
2.  Add the `hostel-management` project as a web artifact or dynamic web module deployment.
3.  Start the Tomcat Server.
4.  Open your browser and navigate to:
    ```
    http://localhost:8080/hostel-management/
    ```
5.  Log in using any of the pre-loaded student registration numbers:
    *   **Registration No**: `STU001` (Alice Johnson - Room 101)
    *   **Registration No**: `STU002` (Bob Smith - Room 101)
    *   **Registration No**: `STU005` (Emma Watson - Room 203)
    *   **Password**: `password123` (Standard default seed password for all students)

---

## 🎯 Key Application Features Implemented

*   **Transactional Room Allocations**: Student room transfers automatically adjust the old and new room current capacities and status labels within a single database transaction context, guaranteeing data consistency.
*   **Responsive Student Dashboard**: Styled with a customized CSS palette (slate navy, emerald, soft card frames, and glassmorphism) using Bootstrap 5.
*   **Security Access Filter Filters**: Non-logged-in session requests are block-redirected to the portal landing page automatically.
*   **Print-Optimized Invoices**: Students can generate clean, printable payment receipts that format perfectly on paper or as PDF with `Ctrl+P`.
*   **Zero-Dependency AJAX API**: Fetching available rooms uses lightweight manual JSON serialization, avoiding libraries classpath version mismatches.
