# CampusBites – ER Diagram Design

## 1. Project Overview
CampusBites is a food delivery application designed for REVA University. It allows students to order food from campus restaurants, make payments, and receive food deliveries through riders.

This project focuses on designing an Entity Relationship Diagram (ERD) based on the business requirements provided in DBMS Assignment 1.

## 2. Objectives
- Identify entities and their attributes.
- Identify relationships between entities.
- Define cardinality (1:1, 1:N, M:N).
- Identify weak entities and identifying relationships.
- Represent unary (recursive) relationships.
- Define participation constraints.
- Validate the ER diagram against business rules.

## 3. Entities Used

The ER diagram contains the following entities:

1. Restaurant
2. MenuItem
3. Customer
4. Address
5. Order
6. OrderItem (Weak Entity)
7. Rider
8. Payment
9. Rating
10. PromoCode

## 4. Relationships

The main relationships in the CampusBites ER diagram are:

- Restaurant offers MenuItems.
- Customer places Orders.
- Customer has Addresses.
- Order contains OrderItems.
- Order refers to MenuItems through OrderItem.
- Restaurant prepares Orders.
- Rider delivers Orders.
- Order has Payment.
- Customer gives Rating.
- Order receives Rating.
- Order uses PromoCode.
- Rider refers another Rider.

## 5. Special Features
- **Weak Entity:** OrderItem depends on Order for its existence.
- **Identifying Relationship:** Order contains OrderItem.
- **Many-to-Many Relationship:** Order and MenuItem through OrderItem.
- **Unary Relationship:** Rider refers another Rider.
- **Relationship Attributes:** Quantity and price at the time of ordering are recorded for OrderItem.

## 6. Files Included

| File Name | Description |
|---|---|
| `README.md` | Project documentation |
| `RollNo_Name_ERD.pdf` | Assignment report and ER diagram |
| `RollNo_Name_ERD.drawio` | Editable ER diagram |

## 7. Tools Used
- Draw.io (diagrams.net)
- MySQL Workbench (as required for database modelling practice)
- Git and GitHub

## 8. Conclusion
This project demonstrates the conceptual database design of the CampusBites food delivery application. The ER diagram represents the entities, attributes, relationships, cardinalities, and participation constraints based on the given business requirements.

The design helps understand how database modelling converts real-world business requirements into a structured database design.

---
**Course:** DBMS and SQL Laboratory  
**Assignment:** DBMS Assignment 1  
**Institution:** REVA University  
**Project:** CampusBites – ER Diagram Design
