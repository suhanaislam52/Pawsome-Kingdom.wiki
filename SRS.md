 # Good Home for Pets
**_Software Engineering_**

**_Course Code: CSE327_**

**_Faculty: MMA1_**

# Prepared By:
- **Subah Mantaka[2021113642]**
- **Suhana Islam[2131550642]**
- **Syeda Nusaiba Sharifeen[2132576642]**

## Contents:

1. Introduction

1.1 Purpose

1.2 Intended Audience

 1.3 Intended Use

 1.4 Product Scope

1.5 Risk Definitions

2. Overall Description

2.1 User Classes and Characteristics

2.2 User Needs

2.3 Operating Environment

2.4 Constraints

2.5 Assumptions

3. Requirements

3.1 Functional Requirements

3.2 Non Functional Requirements

4. Appendices

A Glossary

# 1. Introduction
## 1.1 Purpose
The goal of this project is to create a user-friendly website for a pet shop. Customers can view various pet products on the website, along with other details like availability, costs and pictures of the pets and other accessories. The website will allow the shop staff to access an admin panel where they can change product details. 

## 1.2 Intended Audience
The primary audience for this website includes:

* Customers: Pet owners or individuals looking for pet-related products who want a convenient online shopping experience.
* Admins: Staff members or managers at the pet shop responsible for maintaining accurate product information and tracking inventory.

## 1.3 Intended Use
This website is intended to simplify the process of purchasing pet supplies and managing inventory for both customers and administrators. 
*Customers will be able to:
** View product details such as images, availability, and prices.
**Track their orders to stay updated on the status of their purchases. 
*Admins will use the site to update product availability and prices as they find necessary and fit. 

## 1.4 Product Scope
The website aims to create a streamlined and interactive online shopping platform for a pet shop, which includes:

A customer portal for browsing products, viewing detailed information, and tracking orders.
An admin dashboard for updating item availability and prices. The system will focus on ease of use and efficiency to ensure an accessible experience for both customers and admins.

## 1.5 Risk Definitions

The following are the possible associated risks with our website  "Good Home for Pets". These will require possible mitigations to reduce the risks.


 ### i) Data Security Risks:
There is a slight risk of insecurity associated with user data such as personal information, payment details, login password, etc. Hence high security protocols are needed as a mitigation to keep the sensitive data secure and it should also comply with the privacy standards.

### ii) Payment Processing Risks:
Errors while handling payment information can lead to failed money transaction between the user and the system. Inaccurate calculation of the bill may become a hassle for the user. As a way of mitigation, we have to have to use  proper payment processing methods to ensure to the users that our website is reliable for money transactions.

### iii) Inventory Management Risks:
Inaccurate display of information about our products on our website will cause trouble for both the users and as well as the admin. If products are out of stock but on website it is showing in stock will lead to user not receiving their product at the end of the day and for the admin there will be miscalculation of orders. Eventually the admin might start losing more customers as they might get the impression about poor customer service and that the website isn't reliable to order. As a result, up-to-date data about product availability needs to be displayed on the website(mitigation).

### iv) User Account Management Risks:
A user might face some login issues, password recovery , forgotten password issues or any other account related issues which might hamper with the customer usability of the website. Hence strong account management functionality is required to ensure a smooth user experience(mitigation).

### v) Website Being Down:
At times server might be down due to technical issues which the users might find it frustrating. This causes them inconvenience as they cannot order in that time or even confirm their orders or even check their order status. Especially during money transactions, this might arise as a big problem, the user might be in dilemma whether the money transaction was successful or not. Even for the Admin it might be inconvenient as during that time they are going to face sale loss. Hence, the website needs to be reliable site performance is important to meet the user demand and maintain site accessibility(mitigation).

# 2. Overall Description

This section of the SRS will highlight the main purpose of the "Good Home for Pets" ecommerce website along stating its key features. This website aims to offer a user-friendly site for the pet owners who wishes to own a pet or purchase any pet-related products from this site. The following highlights the user classes and their corresponding characteristics. Different possibilities of users are listed below but **lets emphasize on the fact that the only users of this website will be Customer and Admin.**

## 2.1 User Classes and Characteristics

### Primary user
### i) Customer:
**Description:** The primary users of this website are the customers who are the pet owners or pet enthusiasts willing to purchase a pet or any pet-related products. 

**Characteristics:**
- This website is primarily or those  who are owns a pet, wants to purchase a pet or simply are interested about pet care.
- Customers can be from any age group, frequently starting from young adults to senior citizens.
- This website is designed in such a way so that people who are familiar to online shopping can use it easily. However, who are unfamiliar with online shopping can still use it.

### Secondary User
### ii) Admin:
**Description:** Admin refers to the individual who is the owner of the website and in charge of website maintenance, product management and customer support.

**Characteristics:** 
- Admin is in control of the entire website. Admin can change any information displayed on the website, updates the product information and also takes care of the maintenance issues.
- Admin must know how to manage the database.
- Admin must be familiar with the website administration

### Buyers
Though we will be having only **Customer** and **Admin** as the only users for this website, other types of people who are indirectly uses the website. They are not primary or secondary user.

### iii) Gift Buyers:

**Description and Characteristics:**
People who are willing to purchase a pet as a gift for other.
### iv) Pet Caregivers: 

**Description and Characteristics:**
People who are responsible for taking care of someone else's pet and are willing to buy pet-related products.
### v)Rescue Organizations:

**Description and Characteristics:**
People who are purchasing pet products to take care of the pets in their shelter.

## 2.2 User Needs
Now lets discuss the needs of the users we are going to primarily focus on-**Customer** and **Admin**

**i)Customer Needs:**

- Customers would want to purchase their desired pet or pet-related items using this website

- They would want to search their interested products on this webpage

- Having the access to creating their own accounts in this website will help them to save their personal information while making any future purchases

- Customers would want to add, remove or view items in their cart anytime

- They would also like to check the order status of any orders which they had placed earlier

- Sometimes Customers would like to add their interested products to the wishlist option so that they can order them in the future

- Customers would like an easy and smooth payment process for money transactions so that they can rely on the website

- Customers would like their personal information and payment information to be secure

- If needed, they would also like to complain from the official website regarding any mishaps they encounter or any problem with the service which wasn't up-to the mark

- Those who are unfamiliar to online shopping would like to have an access to a simple "Help" section which would guide them how to use the website smoothly


**ii) Admin Needs:**

- Admin should be able to access any registered Customers' profile

- Admin can add, delete, edit any existing information displayed on their webpage regarding any of their products

- Admin can update any order status of the customers manually

- Admin can access any complaints lodged by the customers and respond to them

- Furthermore, Admin should be in full control of the server maintenance

## 2.3 Operating Environment

This section will describe the tools, software, frameworks and interfaces we are going to use for designing our system.

**Programming Languages and Framework:**

- We aim to use Python as our programming language for our system and Django as our web framework. Django is primarily used for python's framework.

**Database:**

- User’s data will be stored in MySQL database

**Cloud Infrastructure:**

- GitHub will be used to keep our code and the entire project as backup and can be easily accessed as well


**Front end Templates:**

- HTML, CSS, JavaScript will be used to design the front end templates to ensure a user-friendly interface.


**Back end:**

- Django and Python Framework is used for the back end part of the system.

**Payment Processing:**

- local database will be used to verify the confirmation of successful money transactions without the need of any payment gateway. Payment Gateway refers to technology which handles money transactions. It acts as an intermediate between website and financial institution such as bank.

**Logging in:**

- Django’s existing framework will handle login issues 

**Admin Panel:**

- Django's existing admin panel will be used modifying it slightly with the help of jazzmin

## 2.4 Constraints

**1) Technical Constraints**

**Hosting and Storage:** Limited server resources or data storage capacity may impact performance, particularly during peak usage times.

**Browser Compatibility:** The shop may need to be optimized only for modern browsers, possibly limiting compatibility with outdated or less commonly used browsers.

**API Limitations:** Integrations with third-party services (like payment gateways, shipping providers, or inventory management tools) depend on the API limitations of those services, including rate limits and feature availability.

**2) Performance Constraints**

**Response Time:** The site must ensure a specific load time for optimal user experience, ideally below 2-3 seconds per page load, which can be challenging with complex pages or during high traffic.

**Concurrent Users:** The system might be constrained by the maximum number of concurrent users it can support, especially during peak shopping times.

**Throughput:** Constraints on server resources may limit transaction processing speed, affecting checkout times and overall user experience.

**3) Security and Compliance Constraints**

**Compliance Requirements:** The e-commerce shop must comply with various regulations, such as GDPR (General Data Protection Regulation) for handling user data or PCI-DSS (Payment Card Industry Data Security Standard) for processing payments, which may restrict design and data handling practices.

**Data Protection:** Sensitive data such as user credentials and payment information must be encrypted and stored securely, limiting certain storage and processing options.

**Security Protocols:** The shop must use secure protocols (e.g., HTTPS) to protect data in transit, and implement strong authentication mechanisms, which may limit the options for single sign-on or third-party login.

**4) Time Constraints:**

**Project Deadline:** We need to complete this project within 10 weeks. To fulfil this, we need to meet multiple deadlines every week and stay connected through Trello and Discord.

**Maintenance Windows:** Limited time for maintenance or updates may require careful scheduling to avoid downtime during peak shopping hours.

## 2.5 Assumptions

There are several key assumptions that can be detected for this system:

**User Assumptions:**
* The customers can read English and is familiar with basic domain terminology.
* Users will have internet access to browse and make purchases on the site.
* Users are expected to have a basic understanding of how to navigate a website or mobile app.

**Business Operations Assumptions:**
* Inventory and stock information in the database will be updated at regular intervals.
* A payment gateway provider will handle all financial transactions securely and reliably.
* Shipping and delivery logistics are either managed by an in-house team, and delivery timelines are accurate.

**Technical Infrastructure Assumptions:**
* We can afford a large database where we can store all the anticipated volume of products, transactions, and user data.
* Regular backups and recovery solutions are available to prevent data loss.
* The hosting environment will be reliable to handle increases in user traffic.
* We have adequate knowledge about this domain and enough skill set on Python to develop this e-commerce website.

**User Authentication and Security Assumptions:**
* Users are responsible for maintaining their account credentials (username, password etc.) securely.
* Compliance with industry standards for handling payment information, is assumed.
* The system will use secured authentication mechanisms to protect user data.

**Legal and Compliance Assumptions:**
* All data privacy regulations are met, and the shop will have a privacy policy and terms of service.
* Customers will follow terms of service and that the business will operate legally within its jurisdiction.

**Performance Assumptions:**
* The e-commerce shop will meet performance benchmarks, such as acceptable page load times and responsiveness under peak loads.
* System resources (e.g., database capacity) will be available to handle traffic surges, especially during sales or holidays.

**Maintenance and Support Assumptions:**
* Regular system maintenance will be conducted to fix bugs, update features, and improve security.
* Support staff are available to address technical issues and customer inquiries.

In order to shape this system’s architecture, these assumptions should be validated over time to ensure they hold true.


##  3.1 Functional Requirements

**a)User Story (Managing Cart Items)**

**Goal:** **As a** Customer,**I need** to add, delete or view my items in my cart **so that** I can easily confirm my items before making a purchase. 

**Confirmation:**

i) **Success Scenarios:** Customer confirms order after making changes to the cart

- The User adds an item to the cart and the total price and quantity is displayed

- The User deletes and item from the cart and the updated total price and quantity is displayed

- The User can view the current added items in their cart before confirming their order

- The User can change the quantity of the product chosen 

- The User confirms the order after making all the changes

- Order is confirmed by the system

ii)**Failure Scenarios:** display message

- "Out of Stock" message is displayed when User tries to add an item to the cart

- "Item not found" message is displayed when the User tried to delete an item from the cart

- "Error" message is displayed when the User tries to view their items in the cart

- "Order not confirmed" message is displayed after User clicks on proceed to "Payment"

- Website keeps on loading due to slow internet connection which User is unaware of the current order status
 
**b)User Story (Managing Wishlist)**

**Goal:** **As a Customer**, **I need** to add items of my interest to my wishlist **so that** I can easily find  and order them in the future whenever needed.

**Confirmation:** 

i)**Success Scenarios:** The Customer can add, remove or view their wishlist

- User adds an item to the wishlist and it appears in the wishlist

- User removes an item from their wishlist when it is no longer of their interest

- User can access their wishlist items anytime and view them

- User can add any item from their wishlit to the cart for purchase


ii)**Failure Scenarios:** displays a message

- "Item already added to wishlist" message is displayed when the User tried to add an item which has already been added to the wishlist previosuly

- "Item could not be added to wishlsit" message displayed when there is some technical error with server preventing the user to add an item to wishlsit

- "Item not available" message is displayed when User is trying to add or view an item from wishlist which is no longer available

**c)User Story (View Profile)**

**Goal:** **As a** Customer,**I want** to view my profile information **so that** I can confirm that my personal details, such as contact information and address, are correct. 

**Confirmation:**

i) **Success Scenarios:** Customer navigates to their profile page. 
- The User can see their details such as their name, email, shipping address. 

- The User can edit their details if they see anything is incorrect. 

ii)**Failure Scenarios:** display message

- "Failed to load" message is displayed when User tries to view their profile but the page fails to load.

- Website keeps on loading due to slow internet connection due to which the customer cannot view the details in their profile. 

**d)User Story (View Order)**

**Goal:** **As a** Customer,**I want** to view my order history **so that** I can keep track of my order.  

**Confirmation:**

i) **Success Scenarios:** Customer navigates to their View Order page. 
- The User can see the order status and know when to expect delivery. 

- The User can view their order history. 


ii)**Failure Scenarios:** display message

- "Failed to load" message is displayed when User tries to view their order status. 

- Website keeps on loading due to slow internet connection due to which the customer cannot view the details of their order. 


**e)User Story (Payment)**

**Goal:** **As a** Customer,**I want** to pay for my purchase securely **so that** I can complete my purchase with confidence. 

**Confirmation:**

i) **Success Scenarios:** Customer navigates to their payment page. 
- The User can proceed to enter their payment details. 

- The User enters the correct information and a "Payment Successful" message is displayed.

ii)**Failure Scenarios:** display message

- "Failed to load" message is displayed when User tries to process their payment but the page fails to load.

- The User enters incorrect payment information and a "Payment Unsuccessful" message is displayed. 

- Website keeps on loading due to slow internet connection due to which the customer cannot view the details in their profile. 

**f)View Product**

**Goal:** As a customer, I need to view products to know the kinds of commodities this website offers.

**Confirmation:**

* The products will be displayed in multiple categories.
* By clicking any category, the customer will be able to view products that falls under that category.
* Product title, availability and rating will be displayed under each product’s picture.
* Customers can see the product price, along with any applicable discounts or promotions.
* By clicking any product picture, the customer will be able to view detailed description including features, specifications, materials, dimensions, colours and sizes of the product. 
* Moreover, the customer gets the option to directly add the product to the cart or to the wish list from view product page.
* High-quality images of the products will be displayed and the customer can zoom in and move the pictures to get a good view of the item.


**g)Search Product**

**Goal:** As a customer, I want to search products on the website so that I can quickly find items that meet my needs.

**Confirmation:**

* A search bar is prominently available at the top of every page of the website, so customers can access it at any time.
* As customers begin typing, suggestions appear based on popular or relevant products, categories, or recent searches.
* Based on the entered keywords, related items are displayed.
* If no results match the search, customers see a message “No products found”

##  3.2 Non-Functional Requirements
Non-functional requirements are not directly related to functional behaviour and user interactions of the system. But it is as significant as functional requirements to shape the system’s architecture.

**Performance Requirements:**
* Pages should load within 2-3 seconds, including images and media to improve user retention.
* System responses for user actions (e.g., adding to cart, searching) should occur within 1 second for smooth interaction.
* The system must support high volumes of traffic (e.g., 5,000 concurrent users during peak times) without degradation in performance.
* The website must be scalable to handle sudden increases in traffic, such as during seasonal sales or promotions.
* Queries should execute within milliseconds to avoid slow response times on product search, checkout, or inventory updates.

**Safety Requirements:**
* Daily backups should be maintained to safeguard user data, product inventory, and transaction records.
* A comprehensive disaster recovery plan should be in place to restore the website to full operation within 2 hours of a major failure.
* The website should have robust error-handling mechanisms in place to capture and log errors without exposing sensitive information to the user.
 
**Security Requirements:**
* The privacy of the user’s identity, personal information and payment details will be ensured so that they feel free to share information with the system.
* The website must comply with security standards for payment processing and data privacy.
* Sessions should be securely managed, with a timeout period set (e.g., 30 minutes of inactivity) to prevent unauthorized access.
* User sessions should be invalidated upon logout to prevent session hijacking.

**Quality Requirements:**
* The system shall be compatible with a variety of devices and platforms, including iOS, Android, Windows, and Linux, with consistent performance and design across all platforms.
* The system shall provide a 24/7 helpline to handle the issues of the users. 
* The website should provide an intuitive user interface, enabling users to easily navigate, search for products, and complete transactions.
* Product information, inventory levels, and pricing should be accurate and synchronized across the system.

# 4.Appendices:
## Appendix A
## Glossary:

Lets define some keywords used in this entire SRS:

| Term            | Definition |
|-----------------|-----------------|
| Admin           | Individual owning the website and is responsible for managing the backend of the website | 
| Customer        | One of the users of the website  | 
| Data Security   | Safety Protocols taken to keep the user's personal information, login information, payment credentials secure |
| Database        | MySQL will be used to store the data |
| Django          | High-level Python framework used for backend of the website. Django offers admin panel and login page by default |
| Frontend templates | Graphical user interface which is built with the help pf HTML,CSS and Javascript |
| GitHub          | Platform for storing the entire codebase and database of the project |
| Inventory Management | Process of updating the product availability in the website |
| Local Database | MySQL |
| Payment Gateway | An intermediate between the website and Bank while handling money transactions |
| Mitigation      | Steps taken to reduce the risks |
| Server          | Computer System used to store website's files and data |


