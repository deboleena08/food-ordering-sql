**🍽️ Food Ordering Database — SQL Mini Project**



**📌 Project Overview**



This is a **SQL mini-project** for a simple food ordering, built using **MySQL**.

It covers all major SQL operations:



&nbsp;   DDL   (Create Database \& Tables)

&nbsp;   DML   (Insert Sample Data)

&nbsp;   JOINS   (Reports \& Analytics)



---



🗂 Database Schema



1\. Customers Table  



Stores customer details.



| Column       | Type         | Description                 |

| ------------ | ------------ | --------------------------- |

| customer\_id | INT (PK)     | Unique ID for each customer |

| name         | VARCHAR(100) | Customer name               |

| phone        | VARCHAR(15)  | Contact phone number        |

| email        | VARCHAR(100) | Unique email                |



---



2\. Menu Table  



List of dishes \& their prices.



| Column     | Type          | Description    |

| ---------- | ------------- | -------------- |

| item\_id   | INT (PK)      | Unique item ID |

| item\_name | VARCHAR(100)  | Dish name      |

| price      | DECIMAL(10,2) | Price in INR   |



---



3\. Orders Table  



Stores payment \& order info.



| Column        | Type          | Description        |

| ------------- | ------------- | ------------------ |

| order\_id     | INT (PK)      | Unique order ID    |

| customer\_id  | INT (FK)      | Linked to customer |

| order\_date   | TIMESTAMP     | Auto-set date/time |

| total\_amount | DECIMAL(10,2) | Order amount       |



---



4\. Order Items Table  



Details of each ordered item.



| Column          | Type     | Description         |

| --------------- | -------- | ------------------- |

| order\_item\_id | INT (PK) | Unique line item ID |

| order\_id       | INT (FK) | Linked to order     |

| item\_id        | INT (FK) | Linked to menu item |

| quantity        | INT      | Quantity ordered    |



---



&nbsp;  🛠 Features Implemented



1️⃣ DDL — Create Database \& Tables  



&nbsp; Database: `food\_ordering`

&nbsp; Tables with   Primary Keys, Foreign Keys, and proper constraints.



2️⃣ DML — Sample Data  



&nbsp; \* 13 customers (Indian names \& phone numbers)



&nbsp; \* 20+ menu items (popular Indian dishes with prices)



&nbsp; \* Orders placed by most customers



&nbsp; \* Some customers have   no orders   (for query testing)



3️⃣ JOINS - Analytics



&nbsp; \* All orders with customer names



&nbsp; \* Detailed bills with item prices



&nbsp; \* Total spent by each customer



&nbsp; \* Most popular dish



&nbsp; \* Customers with no orders







