MEMBER TWO: TECHNICAL ARCHITECTURE AND TECHNOLOGY DECISIONS

1. Shape-of-System Decision and Reason

For FoundIT, we have decided to use a Modular Monolithic Architecture with a RESTful API and Progressive Web Application (PWA).

The system will have different modules for:
1 - User authentication
2 - Role Management.
3 - Lost and found item registration.
4 - Item searching and filtering.
5 - Ownership verification and claim management.
6 - tracking and handover of goods.
7 - Notifications and alerts.

We chose this architecture because modular monolithic allows us to create different parts of the system and develop them as seperate modules that would work together within one main backend application.

 FoundIT is still at its early development stage, and using microservices would make the project more complicated and expensive to manage. A modular monolithic structure is easier to develop, maintain and test. It will also allow us to add more features in the future as the platform grows.

We also decided to make FoundIT a Progressive Web Application so that students and staff can access it through their web browsers on their phones or computers without needing to download a separate mobile application.

2. Database Decision and How We Plan to Host It

For our database, we have decided to use PostgreSQL,  because it is reliable and suitable for handling the type of information FoundIt will store.

The database will be responsible for storing information such as:
1 - User registration and login details.
2 - Lost and found item records.
3 - Verification questions and answers.
4 - Claims and their approval status.
5 - Custodian information and locations.
6 - Item custody and transfer records.
7 - Handover and audit logs.

For hosting, we plan to use a cloud-based database hosting service such as Supabase. The backend application can be hosted on a platform like Render.

For FoundIT, we chose PostgreSQL as our database because it is reliable, secure and capable of handling the different types of information our system needs to store.

We chose Postgre because,
i . It keeps information
    FoundIT will store different types of information, such as users, lost items, claims, custodians and custody records. PostgreSQl allows us to organize these into related tables and connect them using primary keys and foreign keys.

ii. It provides data security and integrity
   We need to protect student's personal information and prevent unauthorized changes to important records. PostgreSQL supports constraints and access controls that help maintain data integrty.    

iii. It supports transactions
      This is particularly important for FoundIT. 
      Imagine two supports transactions that allow the system to process important operations reliably and prevent conflicting updates.
       PostgreSQL supports transactions that allow the system to process important operations reliably and prevent conflicting updates.

iv. It supports efficient searching
        Students need to search for lost items using categories, dates and campus locations. PostgreSQL supports indexing, which helps make these searches faster.

v. It is open-source and cost-effective.

    PostgreSQL is free to use, so we don't need to pay expensive database licensing fees. This makes it suitable for a student project and an MVP.

vi. It can grow with the system.

    Although we are initially targeting one university, PostgreSQL can support larger amounts of data as FoundIt expands to accommodate more students, staff and campuses.
    Using cloud hosting will also make it easier for students and staff to access FoundIt without depending on a single computer or local server. We will also make use of regular database backups to prevent data loss.

3. What We Plan to Buy and What We Plan to Build

For this project, we have decided that it is better to use existing services for some basic technical requirements while developing the important features of FoundIt ourselves.

Things we plan to buy or use existing services for:
1)Domain name for the FoundIt website.
2)Cloud hosting for the backend.
3)Managed PostgreSQL database hosting.
4)Cloud storage for uploaded pictures and documents.
5)Email delivery services for notifications.
6)SSL certificates and security infrastructure.
7)Backup and monitoring services.

Things we plan to build ourselves:
1)FoundIt website and user interface.
2)User registration and role management.
3)Lost and found item reporting system.
4)Item search and filtering system.
5)Blind ownership verification system.
6)Claim approval and rejection system.
7)Custody tracking and transfer system.
8)Four-digit PIN and QR code handover system.
9)Custody audit log.

The reason for this approach is that buying already available services will save us time and reduce the amount of work involved in building everything from scratch. It will also allow us to concentrate more on the main features that make FoundIt different from other lost-and-found platforms.

In conclusion, we have decided to use a modular monolithic architecture, PostgreSQL as our database, and cloud-based hosting for FoundIt. We will make use of existing services for hosting, storage and other basic technical requirements, while developing the main features of the platform ourselves.
