# FitCore — Gym Management System (CSC584)

A full-stack **Gym Management Web System** developed by students of **UiTM Melaka Kampus Jasin** for **CSC584 — Enterprise Programming**, built using the **Java MVC & DAO** architecture with **Jakarta Servlet**, **JSP / JSTL**, and **Oracle Database**.

---

## ✨ Key Features

- **Staff Authentication & Password Validation**: Staff sign-up, login, session management, and password strength validation (`LoginController`, `SignUpServlet`, `LogoutServlet`, `PasswordValidator`).
- **Operational Dashboard (`Dashboard.jsp`)**: Centralized overview of gym activity, active promotions, and quick navigation across modules.
- **Member Management (`member/`)**: Register, view, update, and manage gym members (`Member`, `MemberDAO`, `MemberServlet`).
- **Staff Administration (`staff/`)**: Create, list, and edit staff accounts (`Staff`, `StaffDAO`, `StaffController`).
- **Equipment & Maintenance Tracking (`equipment/`, `maintenance/`)**: Track gym equipment inventory and schedule or update maintenance logs (`Equipment`, `EquipmentMaintenance`, `EquipmentDAO`, `MaintenanceDAO`).
- **Payments & Promotions (`payment/`, `promotion/`)**: Record membership payments and manage discounts & promotional campaigns (`Payment`, `DiscountsAndPromotions`, `PaymentDAO`, `PromotionDAO`).
- **Reporting (`report/`)**: Generate gym operational and financial reports (`ReportDAO`, `ReportServlet`, `report.jsp`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 21, Jakarta Servlet / JSP, JSTL 3.0 (`jakarta.servlet.jsp.jstl-3.0.1.jar`) |
| **Architecture** | MVC (Servlets + JSP Views + JavaBeans + DAO Pattern) |
| **Runtime Server** | Apache Tomcat 10.1 |
| **Database** | Oracle Database (`ojdbc17.jar`, JDBC Thin Driver) |
| **Frontend** | JSP, HTML5, CSS3, SweetAlert (`js/sweetalert-helper.js`) |

---

## 📁 Project Structure

```text
CSC584/
└── src/main/
    ├── java/
    │   ├── bean/                           # Member, Staff, Equipment, EquipmentMaintenance,
    │   │                                   # Payment, DiscountsAndPromotions
    │   ├── dao/                            # DashboardDAO, LoginDAO, SignUpDAO, MemberDAO, StaffDAO,
    │   │                                   # EquipmentDAO, MaintenanceDAO, PaymentDAO, PromotionDAO, ReportDAO
    │   ├── servlet/                        # DashboardServlet, LoginController, SignUpServlet, LogoutServlet,
    │   │                                   # MemberServlet, StaffController, EquipmentServlet,
    │   │                                   # MaintenanceServlet, PaymentController, PromotionServlet, ReportServlet
    │   └── util/
    │       ├── DBConnection.java           # Oracle JDBC connection utility
    │       └── PasswordValidator.java      # Password policy validator
    └── webapp/
        ├── WEB-INF/lib/                    # ojdbc17.jar, JSTL 3.0 API & implementation JARs
        ├── css/                            # dashboard.css, equipment.css, payment.css, payment-pricing.css, report.css
        ├── js/sweetalert-helper.js         # Alert & confirmation UI helpers
        ├── equipment/                      # addEquipment.jsp, editEquipment.jsp, listEquipment.jsp
        ├── maintenance/                    # addMaintenance.jsp, editMaintenance.jsp, listMaintenance.jsp
        ├── member/                         # addMember.jsp, editMember.jsp, listMember.jsp
        ├── payment/                        # addPayment.jsp, editPayment.jsp, listPayment.jsp
        ├── promotion/                      # addPromotion.jsp, editPromotion.jsp, listPromotion.jsp
        ├── staff/                          # addStaff.jsp, editStaff.jsp, listStaff.jsp
        ├── report/report.jsp               # Operational reports view
        ├── index.jsp                       # FitCore landing page
        ├── login.jsp / signup.jsp          # Staff authentication pages
        └── Dashboard.jsp                   # Main staff dashboard
```

---

## 🚀 Setup & Running Locally (Eclipse + Tomcat 10.1)

1. **Prerequisites**
   - **Java JDK 21**
   - **Apache Tomcat v10.1**
   - **Oracle Database** (configured for `jdbc:oracle:thin:@//localhost:1521/freepdb1`)
   - **Eclipse IDE for Enterprise Java and Web Developers**

2. **Configure Database Connection**
   - Ensure your Oracle database instance is running with the `GYM-MANAGEMENT-SYSTEM` schema/tables ready.
   - Update the JDBC URL, username, or password in `src/main/java/util/DBConnection.java` if your local Oracle setup differs.

3. **Import & Run in Eclipse**
   - **File** → **Import...** → **General** → **Existing Projects into Workspace** → select the `CSC584` folder (`Gym-Management-System`).
   - Add **Apache Tomcat v10.1** in the **Servers** view, attach the project, and start the server.
   - Open **`http://localhost:8080/Gym-Management-System/`** in your browser.
