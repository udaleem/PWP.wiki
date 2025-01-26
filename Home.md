# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: 
The Library Management System (LMS) Web API is a carefully designed tool aimed at helping small libraries manage their resources efficiently. Its primary purpose is to facilitate the organization of books, user interactions, and borrowing activities. Key functionalities include searching for available books, managing borrowing and returns, and keeping track of user accounts.

The API operates as one part of a broader system that also includes a client application for user interactions and optional auxiliary services for automating certain processes, such as overdue book notifications. Following REST principles and Resource-Oriented Architecture (ROA), the LMS API is structured to ensure ease of integration, modularity, and scalability, aligning with modern best practices in API development.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: 
### API Design and Key Resources  

The **Library Management System (LMS) Web API** consists of five core resources. These resources manage the essential operations of a library system while maintaining modularity and adhering to REST principles. The main concepts and their relations are described below:

#### 1. **Books Resource**  
- **Attributes:**  
  - `Title`  
  - `Author`  
  - `Year of Publication`  
  - `ISBN`  
  - `Genre`  
  - `Availability Status`  
- **Functionality:**  
  - `GET /books`: Retrieve a list of all books or search by title, author, or genre.  
  - `POST /books`: Add a new book to the library.  
  - `PUT /books/{id}`: Update the details of an existing book.  
  - `DELETE /books/{id}`: Remove a book from the library's catalog.  

#### 2. **Users Resource**  
- **Attributes:**  
  - `User ID`  
  - `Name`  
  - `Department`  
  - `Email`  
- **Functionality:**  
  - `GET /users`: Retrieve a list of all users.  
  - `POST /users`: Register a new user.  
  - `PUT /users/{id}`: Update user information.  
  - `DELETE /users/{id}`: Remove a user from the system.  

#### 3. **Borrow Records Resource**  
- **Attributes:**  
  - `Borrow Date`  
  - `Return Date`  
  - `Due Date`  
  - `Book ID`  
  - `User ID`  
- **Functionality:**  
  - `GET /borrow-records`: Retrieve borrow records, filter by user or book.  
  - `POST /borrow-records`: Create a new borrow record (i.e., a user borrows a book).  
  - `PUT /borrow-records/{id}`: Update the return date when a book is returned.  

#### 4. **Overdue Notifications Resource (Auxiliary Service)**  
- **Attributes:**  
  - `Notification ID`  
  - `User ID`  
  - `Book ID`  
  - `Due Date`  
  - `Notification Status`  
- **Functionality:**  
  - `GET /overdue-notifications`: Fetch records of overdue notifications.  
  - `POST /overdue-notifications`: Send a new notification for overdue books.  

#### 5. **Authentication Resource**  
- **Attributes:**  
  - `User ID`  
  - `Password`  
  - `Access Token`  
- **Functionality:**  
  - `POST /auth/login`: User login and token generation.  
  - `POST /auth/logout`: Invalidate the user's session.  



---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 
## Client Application

The **Client Application** is a web-based interface that enables users to interact with the functionalities of the LMS API. It leverages at least three API resources using JavaScript for asynchronous HTTP requests. The application offers the following features:

### 1. **Book Search and Borrowing Interface**
- **Search Books:** Users can search for books by title, author, or genre.  
- **Borrow Books:** Users can borrow available books, triggering updates in the borrow records.  
- **View Borrow History:** Users can view their borrowing history, including due dates.  

### 2. **User Management Interface (For Librarians)**
- **Add or Remove Books:** Librarians can update the library's book catalog.  
- **Manage Users:** Librarians can register new users and manage existing user data.  

### 3. **Notifications**
- **Overdue Alerts:** The interface displays alerts for overdue books, pulled from the auxiliary service.  




## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: 
## Related Work

### simpleLibAPI

An example of an API that resembles the functionality provided by the proposed Library Management System (LMS) API is the **simpleLibAPI**. This API is designed to manage library resources, such as books and authors, efficiently. It provides a variety of endpoints to perform CRUD operations for managing library data.

#### Functionality
The simpleLibAPI offers the following features:
- **Book Management**: Add, update, delete, and retrieve information about books.
- **Author Management**: Manage author details, including creating, updating, and deleting author profiles.
- **Search Capabilities**: Search for books and authors using query parameters.

#### API Classification
The simpleLibAPI falls under the **CRUD REST** category. This classification is based on the following factors:
- **RESTful Principles**: The API adheres to REST principles, using HTTP methods (GET, POST, PUT, DELETE) to perform operations on resources.
- **Resource-Based Design**: Resources such as `books` and `authors` are exposed through meaningful URIs (e.g., `/books` and `/authors`).
- **Stateless Communication**: Each request contains all the necessary information for processing, making the interactions stateless.

However, the API does not include hypermedia-driven features (HATEOAS), which would qualify it as pure REST. As such, it is classified as CRUD REST rather than hypermedia-driven REST.

#### Example Client
A sample client that interacts with the simpleLibAPI could be a **React-based library management dashboard**. This client utilizes the API's endpoints for the following functionalities:
- Search for books by title, genre, or author.
- View detailed information about books and authors.
- Manage the library catalog by adding, updating, or removing resources.

#### References
- [simpleLibAPI Repository](https://github.com/BassemGhoniem/simpleLibAPI)


---

## Use of AI
I used ChatGPT for assistance in sentence structuring. I provided ChatGPT resources, and my thoughts and got assistance in writing. 

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 