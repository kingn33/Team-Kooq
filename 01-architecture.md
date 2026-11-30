1. Determine The Architectural Layer and Step.
 1.1 Introduction:
     Foundit is a campus-focused lost-and-found platform designed to help students, staff, rightful owners, and institutional custodians manage lost and recovered items within a university. The system replaces the normal more stressful methods that may not have a final end product, methods such as WhatsApp groups and temporary social media posts, with an online centralised registry that provides searching, reporting, ownership verification, and secure handover.

     To support these functionalities, FoundIt requires a backend architecture that can process user requests, enforce security rules, verify ownership claims, and maintain accurate records of custody changes.

     The backend is responsible for ensuring that the application operates securely, consistently, and reliably, especially when handling sensitive information such as student identification details, private ownership verification answers, user account information, and pickup authorization credentials.


 1.2 Selected Architectural Layer
     Selected Layer: Backend/Application Server Layer
          FoundIt will adopt a server-side backend architecture built around a centralized application server. The backend will serve as the intermediary between the frontend user interface and the database.

          The frontend will allow users to interact with the application by searching for items, viewing listings, and submitting claims. These requests will be sent to the backend through REST API endpoints. The backend will process the requests, validate the information, enforce access permissions, and communicate with the database before returning appropriate responses.

          The backend/application server layer is selected because FoundIt requires more than simply displaying information. It must enforce important rules concerning privacy, authentication, item ownership, claim approval, custody transfers, and physical handovers.

          The backend will be designed as a modular monolithic application. This means the backend will initially run as one application but will be divided into separate modules responsible for different functionalities. This approach is suitable for the MVP because it simplifies development, deployment, testing, and maintenance without preventing future expansion.


 1.3 Architectural Step
    Selected Step: Backend Architecture Design and Implementation Planning
          The architectural step for FoundIt is the design and planning of the backend application layer. During this step, the backend is broken down into smaller components, the responsibilities of each components are defined, the technologies are selected, and the communication between componenets is established.

           This step involves identifying how the backend will:
                1. Receive requests from the frontend.
                2. Authenticate and identify users.
                3. Validate submitted data.
                4. Enforce role-based permissions.
                5. Execute the application's business rules.
                6. Retrieve and store information in the database.
                7. Protect sensitive information from unauthorized access.
                8. Return appropriate responses to the frontend.
                9. Record important actions in the custody audit log.
                10. Handle errors and unsuccessful operations.

          This architectural step is important because it establishes a clear structure before implementation begins.  


1.4 Why This Layer and Step are Appropriate for FoundIt
        The Backend/ApplicationServer Layer is appropriate for FoundIt because most of the system's critical operations depend on server-side processing.

        For example, when a student submits a claim for a found item, the backend must verify the student's identity, retrieve the private verification challenges, compare the submitted answers, enforce the attempt limit, determine whether the claim should be approved or require manual review, and update the item's status.

        These operations must not be controlled exclusively by the frontend because users could manipulate frontend code or send unauthorized requests directly to the server.

        The selected layer and step will support the following objectives:
        - Security
        - Data integrity
        - Maintainability
        - Scalability
        - Reliability
        - Auditability

1.5 Architectural Approach
        FoundIt will use a layered backend architecture within a modular monolith.
        
        This means that although the backend is deployed as a single application initially, it will contain distinct internal layers and modules.

        The architecture will follow this general request flow:
          User
           |
           v
        Frontend Application
           |
           v
        REST API / Routes
           |
           v
        Middleware
           |
           v
        Controllers
           |
           v
        Services (Business Logic)
           |
           v
        Repositories / Database Access
           |
           v
        PostgreSQL Database

        Each layer will have a defined responsibility, reducing unnecessary coupling between the frontend, business logic, and database.

        This architecture will be used for the MVP because it provides sufficient structure FoundIt's requirements while avoiding the additional complexity of deploying multiple independent backend services.

 2. Define the Componenets of the Backend
    The backend of FoundIt will be made up of different components that will work together to make the application function properly. Each component will have its own responsibility, instead of putting all the code and functions in one place.

    I chose to separate the backend into these components because it will make the system easier to understand, develop, maintain, and update in the future. Since FoundIt has different functions like user registration, logging lost and found items, verifying claims, managing custody and completing handovers, each of these functions needs to be handled properly.

    The main components of the backend include the API routes, middleware, controllers, services, data access component, database, authentication and role management, claim verification, custody management, handover, and notification components.

  2.1 API/Routing component
     The API and routing component is the part of the backend that receives requests from the frontend and directs them to the appropriate part of the backend.

     For example, when a student wants to view found items, create a listing, or submit a claim, the frontend will send a request to the backend through an API endpoint. The routing component will determine which controller should handle that request.

     FoundIt will use REST API endpoints to allow communication between the frontend and backend.

     Its responsibilities include:
     - Receiving requests from the frontend.
     - Creating and organizing API endpoints.
     - Directing requests to the correct controller.
     - Supporting HTTP methods such as GET, POST, PATCH and DELETE.
     - Organizing routes according to their functions.  

 2.2 Middleware Componenet
    Middleware is made up of functions that run when a request is being processed by the backend. It helps check requests before they are allowed to continue to the controller.

    I included middleware because FoundIt needs to make sure that users are authenticated, have the correct permissions, and are submitting valid information before they can perform certain actions.
    
    Its responsibilities include:
    - Checking whether a user is logged in.
    - Verifying authentication tokens.
    - Checking user roles and permissions.
    - Validating incoming information.
    - Limiting repeated requests to sensitive endpoints.
    - Handling errors during request processing.

    Types of middleware FoundIt will use
        Middleware	            |    What it does
        Authentication Middleware   |	Checks whether the user is authenticated
        Authorization Middleware    |	Checks whether the user has permission to perform an action
        Validation Middleware	    |   Checks whether submitted data is valid
        Rate-Limiting Middleware    |	Limits repeated requests, especially claim attempts
        Error-Handling Middleware   |	Handles errors and returns appropriate responses 

     For example, if a student tries to confirm that an item has been received at a hostel porter lodge, the middleware will check if the user is logged in and whether the user has the Custodian role. If the user is not authorized, the request will be rejected instead of allowing the student to perform the operation.

 2.3 Controller Componenet
    Controllers are responsible for handling requests after they have passed through the necessary middleware. They receive information from the request and communicate with the appropriate service to perform the operation.

    I see controllers as the part of the backend that connects the API routes to the actual logic of the application. They receive the request, pass the necessary information to the service, and return the result to the user.
   
    Its responsibilities include:
    - Receiving requests from the routes.
    - Extracting information from the request.
    - Calling the appropriate service.
    - Returning responses to the frontend.
    - Handling errors that occur during the request.
    - Making sure responses are properly formatted.      

    Controllers FoundIt will have
    Controller	      |  Function
    AuthController    |	Handles registration and login requests
    ItemController    |	Handles lost and found item operations
    ClaimController   |	Handles ownership claims
    CustodyController |	Handles custody transfers and custodian operations
    HandoverController|	Handles item pickup and handover

    The controller will not be responsible for deciding whether the student is the rightful owner. That decision will be handled by the service component.

 2.4 Service / Business Logic Component
    The service component is where most of the main logic and rules of FoundIt will be handled. It is responsible for making sure that operations performed in the system follow the requirements of the project.

    I consider this one of the most important backend components because FoundIt has rules that must be followed, especially when it comes to claims, custody transfers, item status changes and handovers.
 
    Its responsibilities include:
    - Creating and managing lost and found items.
    - Searching and filtering items.
    - Verifying ownership claims.
    - Enforcing claim attempt limits.
    - Approving or rejecting claims.
    - Managing custody transfers.
    - Generating pickup authorization.
    - Updating item statuses.
    -Triggering notifications when necessary.

    For example, when someone submits a claim for a found item, the Claim Service will check the verification answers, check the person's previous attempts, enforce the cooldown, and determine whether the claim should be approved automatically or sent for manual review.

    This component is important because the rules of FoundIt should be handled by the backend, not just the frontend. This will help prevent users from bypassing the system's rules by manipulating the interface.

 2.5 Data Access/Repository Componenet
     The data access component is responsible for communicating with the database. It handles the operations needed to save, retrieve, update and query information stored in the database.

     I separated this component from the service because I don't want the business logic and database queries to be mixed together. This will make the code easier to organize and understand when we are working on the project.

     Its responsibilities include:
     - Saving new records to the database.
     - Retrieving existing records.
     - Updating records when changes are made.
     - Searching and filtering data.
     - Handling relationships between different records.
     - Supporting database transactions where necessary.

     For example, if the Item Service needs to retrieve all found items in a particular campus zone, it will request the information from the Item Repository. The repository will query the database and return the matching records to the service.

This makes the repository responsible for retrieving the data, while the service is responsible for deciding what to do with that data.

2.6 Database Component
   The database component is where FoundIT will store all the information that needs to be saved and accessed later.This includes user accounts, lost and found items, claims, verification questions, custody records and other important information.
   I chose to include a database component because FoundIt needs a permanent and organized way of storing information. Unlike WhatsApp messages that can become difficult to find or disappear among other messages, the database will allow users to search for listings and allow the system to keep track of items over time.
                Its responsibilities include:
                i- Storing user information.
                ii- Storing lost and found item records.
                iii- Storing claims and their statuses.
                iv- Storing verification challenges.
                v- Storing custodian station information.
                vi- Storing custody transfer records.
                vii- Storing audit logs.
                viii- Maintaining relationships between records.


2.7 Authentication and Role Management Component
    This component will be responsible for verifying users and controlling what they are allowed to do on FoundIt.
    Since FoundIt will be used by students, staff, custodians and administrators, not everyone should have the same permissions. For example, a student should not have the same access as a campus security officer.
    The system will use Role-Based Access Control (RBAC) to determine the permissions given to each user based on their role.

        Its responsibilities include:
        i- Registering users.
        ii- Verifying users during login.
        iii- Managing authentication tokens.
        iv- Identifying the user making a request.
        v- Assigning and checking user roles.
        vi- Restricting access to protected functions.
        vii- Preventing unauthorized users from performing certain operations.

        For example, a student can submit a claim for a found item, but they should not be able to approve another person's claim as a custodian or perform administrative actions. This component will help enforce those restrictions.

2.8 Verification and Claim Management Component
        This component will handle the process of users proving that an item belongs to them. It is one of the main features of FoundIt because the system is designed to reduce false claims and prevent sensitive information from being exposed publicly.
        When a finder logs an item, they will be able to set private verification questions and answers. A person claiming the item will have to answer these questions before the system can approve their claim or send it for manual review.
   
          Its responsibilities include:
        i- Storing private verification questions and answers.
        ii- Receiving answers submitted by claimants.
        iii- Comparing submitted answers with the expected answers.
        iv- Enforcing claim attempt limits.
        v- Applying cooldown restrictions after failed attempts.
        vi- Automatically approving eligible claims.
        vii- Supporting manual claim review.
       viii - Rejecting invalid claims.
        ix - Escalating locked claims to campus security.

        FoundIt will support two verification methods:
       i. Deterministic verification: This is where the system compares the answer submitted by the claimant with the expected answer stored by the finder. If the answers match according to the defined rules, the claim can be automatically approved.

       ii. Manual review: This is used when the answer cannot be verified automatically. The finder or current custodian will review the claimant's answers and decide whether to approve or reject the claim.

2.9 Custody and Audit Management Component
    The custody component will be responsible for keeping track of who is currently holding a found item and where the item is being kept.

     This is important for FoundIt because an item might initially be held by the student who found it before being transferred to a hostel porter lodge or campus security office. The system needs to keep track of these movements so the rightful owner knows where to retrieve the item. 

       Its responsibilities include:
                       i - Recording who currently holds an item.
                       ii - Recording the item's current custody location.
                       iii - Managing transfer requests from finders to custodians.
                       iv - Confirming when a custodian physically receives an item.
                       v - Updating the item's custody status after confirmation.
                       vi - Recording custody changes in the audit log.
                       vii - Keeping a history of important actions involving the item.

2.10 Handover Component
      The handover component will handle the final process of returning an item to its rightful owner.
    After a claim has been approved, the system will generate a pickup authorization for the claimant. When the claimant arrives to collect the item, the finder or custodian will verify the authorization before releasing the item.      

    Its responsibilities include:
                i- Generating pickup authorization after claim approval.
               ii - Providing pickup information to the approved claimant.
               iii - Validating pickup authorization during collection.
               iv - Preventing unauthorized handovers.
                v- Invalidating authorization after successful use.
               vi - Updating the item status to RECOVERED.
               vii - Recording the handover in the audit log.
               viii - Removing recovered items from active search listings.
        For example, if a student successfully claims a lost ID card, FoundIt will provide the student with the required pickup authorization. When the student arrives at the location where the item is held, the authorized person will verify the pickup authorization. Once the handover is successful, the system will mark the item as recovered.
        This component helps connect the online claim approval process to the actual physical return of the item.

 2.11 Notification Component
      The notification component will be responsible for sending updates to users when something important happens in FoundIt.

        For example, a student who reports a lost item should not have to keep checking the platform every day to see if it has been found. The system should be able to notify the student when a new found item matches their lost report.
         Its responsibilities include:
                i- Matching lost reports with found item listings.
               ii - Sending alerts when possible matches are detected.
               iii - Notifying users when claims are approved or rejected.
               iv - Notifying custodians about pending custody transfers.
               v - Sending pickup information to approved claimants.
               vi - Informing users about important changes to their item or claim status.
        The matching process will consider information such as the item category, keywords, and campus zone. According to the PRD, the system will notify users when a match reaches the required score of 70% or higher.

        This component will make FoundIt more convenient for users because they can receive relevant updates without constantly searching the registry.
        
2.12 How the Backend Components Work together
        All the components of the backend will work together to make FoundIt function properly. Each component handles a particular responsibility, but they depend on one another to complete the different operations of the application.

       For example, when a student wants to claim a found student ID card, the process will work as follows:
                1. The student searches for the ID card using the frontend.
                2. The frontend sends a request to the API routing component.
                3. Middleware checks that the student is authenticated and allowed to perform the operation.
                4. The Item Controller receives the request and communicates with the Item Service.
                5. The Item Service retrieves the required item information through the data access component.
                6. The database returns the item information, while sensitive verification details remain private.
                7. The student submits a claim and answers the verification questions.
                8. The Claim Controller passes the claim to the Claim Service.
                9. The Claim Service checks the submitted answers and the student's previous claim attempts.
                10. If the verification is successful, the claim is approved and pickup authorization is generated.
                11. During collection, the Handover Component verifies the pickup authorization.
                12. After the item has been successfully handed over, the system updates the item status to RECOVERED and records the action in the audit log.

                  This shows that the backend components are not working independently. They work together to process requests, manage information, enforce security rules, and ensure that FoundIt operates as expected.




3. Explain Why We Chose the Technology
                For the development of FoundIt, we selected different technologies that will help us build the backend and make the system work properly. We considered the requirements of the project, the type of application we are building, the ease of development, security, and the possibility of expanding the system in the future.

                Since FoundIt is a web-based application that requires user authentication, database management, item searching, claim verification, custody tracking and API communication with the frontend, we need technologies that can support these functions.

                The technologies we selected include JavaScript, Node.js, Express.js, PostgreSQL, Prisma, JWT, bcrypt, Zod, Postman, Git, GitHub, Docker, and an image storage service.
