# FoundIt – Backend Architecture Decisions (Member Two)

## 1. Shape-of-System Decision and Reason

**Decision:** Modular Monolith

We chose to build FoundIt as a **Modular Monolith** instead of using Microservices. With a monolith, all the backend code is kept in one single place, making it fast to build, easy to access, and simple for a small two-person team to manage. By contrast, microservices are great for massive, large-scale platforms, but for our MVP they would be time-wasting, expensive, and overly complicated to set up.

Even though everything lives inside one main application, we are not throwing all the code into one messy pile. Instead, we are structuring it like a building with separate rooms—creating distinct internal modules for **Login/Auth**, **Lost & Found Items**, **Claims Verification**, and **Hostel Custody**. This modular setup saves development time, avoids complex server-to-server networking, and ensures that connected actions—like approving a student's claim and generating their 4-digit pickup PIN—happen together smoothly and reliably.

---

## 2. Database Decision and Hosting Plan

### 2a. Database Choice: PostgreSQL (SQL)
We chose **PostgreSQL** (a relational SQL database) instead of a NoSQL database. A SQL database works like a neatly organized workbook where every table connects cleanly to another. In FoundIt, all our data is strictly linked: **Student A** submits a claim for **Item B**, which is currently being held at **Hostel Porter Lodge C**, and every step is recorded in an audit log.

Furthermore, PostgreSQL supports **ACID transactions and row-level locking**. If two students try to claim the exact same lost item at the exact same second, PostgreSQL acts like a built-in lock that freezes the record for a split second so only one valid claim can go through, preventing double handovers.

### 2b. Hosting Plan: Managed Cloud Hosting
If our database only lived on a personal laptop, the entire FoundIt platform would go offline the moment the laptop closed or lost power. **Hosting** means placing our PostgreSQL database on dedicated cloud servers that stay online 24/7 in a data center.

We plan to host our database on a **managed cloud platform** such as **Supabase** or **Railway** (alongside hosting our backend server on **Render** or **Railway**). Using a *managed* cloud service means the provider automatically handles server maintenance, security encryption, and daily backups, allowing our team to focus completely on building and improving FoundIt.

---

## 3. What to Buy vs. What to Build

Building a software product is similar to opening a shawarma stand: you do not raise chickens, grow wheat, and build your own oven from scratch—you **buy** the bread, spices, and equipment so you can focus your energy on making your signature sauce. Likewise, we are using existing third-party tools for standard infrastructure so we can spend our coding time building FoundIt's unique security features.

### 3a. What We Will "Buy" (Use Existing Services & Tools)
* **Cloud Hosting (Railway / Supabase / Render):** Renting reliable server and database space in the cloud instead of buying and maintaining physical computers.
* **Image Storage (Cloudinary):** Storing heavy photos directly inside our PostgreSQL database would slow down search queries. Using Cloudinary lets us store item photos efficiently while stripping hidden GPS location metadata to protect student privacy.
* **Email Delivery Service (Resend / SendGrid):** Using a dedicated email API ensures that student verification codes and automated lost-item alerts arrive reliably without landing in spam folders.

### 3b. What We Will "Build" (Our Custom Core Features)
* **The Blind Verification Check:** Custom backend logic that hides secret challenge answers from public listings, verifies ownership claims, and locks out anyone who guesses wrong twice (with a 15-minute cooldown) to prevent fraud.
* **The Hostel Custody Tracker:** A digital chain-of-custody workflow that lets finders hand over found items to hostel porters and permanently logs every transfer so nothing goes missing.
* **The 4-Digit Pickup PIN System:** A generator that creates a single-use 4-digit pickup code (valid for 72 hours) for approved owners to show the porter or finder during physical collection.
* **The Auto-Matcher:** A background matching job that compares newly logged found items against active lost reports by category, keywords, and campus zone to alert students automatically.
