# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you can either

* Include an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.
* Deploy your web api in a production environment, as explained in Exercise 3

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Deploy an API in a production environment </li>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
QuizApp is a desktop application designed to provide an interactive quiz experience for users while offering comprehensive management capabilities for administrators. Built with Python and PyQt5, the application serves as a client for a RESTful API that handles all quiz-related data operations.

Goals of the Application

* Provide users with an engaging way to test their knowledge through quizzes

* Allow users to browse quiz content by categories, quizzes, and questions

* Offer administrators full CRUD (Create, Read, Update, Delete) capabilities for managing quiz content

* Present a user-friendly interface with intuitive navigation

Why Users Would Use This Application

* For learners - To challenge themselves with quizzes on various topics at different difficulty levels

* For educators - To create and manage quiz content for teaching purposes

* For knowledge validation - To assess understanding of specific subjects through interactive testing

RESTful API Functionality

The application consumes a RESTful API that provides below functionality.

* User authentication (admin login)

* Category management (CRUD operations)

* Quiz management (CRUD operations)

* Question management (CRUD operations)

* Quiz taking functionality (retrieving questions, submitting answers)

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

### Use Case Diagram

![pwp-usecase drawio (1)](https://github.com/user-attachments/assets/f4ec6d30-4a6f-4162-9f36-0c2f4aaf41ea)

### Use Cases and API Resources

#### User Functionalities

| Use Case             | Description                                               | API Resource(s)                                |
|----------------------|-----------------------------------------------------------|------------------------------------------------|
| Browse Content - View Categories    | View all available quiz categories                        | `GET /category`                                |
| Browse Content - View Category Details| See details of a specific category including its quizzes  | `GET /category/{name}`                         |
| Browse Content - Browse Quizzes       | View all available quizzes                                | `GET /quiz`                                    |
| Browse Content - View Quiz Details    | See details of a specific quiz including its questions    | `GET /quiz/{unique_id}`                        |
| Browse Content - Browse Questions     | View all available questions                              | `GET /question`                                |
| Browse Content - View Question Details| See details of a specific question including options      | `GET /question/{unique_id}`                    |
| Take a Quiz          | Complete a quiz by answering questions                    | `GET /quiz/{unique_id}`, `GET /question`       |

---

#### Administrator Functionalities

| Use Case             | Description                                               | API Resource(s)                                |
|----------------------|-----------------------------------------------------------|------------------------------------------------|
| Admin Login          | Authenticate as administrator                             | `POST /login`                                  |
| Manage Categories    | Create, update, or delete categories                      | `POST /category`, `PUT /category/{name}`, `DELETE /category/{name}` |
| Manage Quizzes       | Create, update, or delete quizzes                         | `POST /quiz`, `PUT /quiz/{unique_id}`, `DELETE /quiz/{unique_id}`   |
| Manage Questions     | Create, update, or delete questions with options          | `POST /question`, `PUT /question/{unique_id}`, `DELETE /question/{unique_id}` |


### API Resource Mapping

The application follows RESTful principles with these main resources,

#### Category Resource: `/category`
- `GET` – List all categories
- `POST` – Create a new category
- `PUT` – Update an existing category
- `DELETE` – Delete a category

#### Quiz Resource: `/quiz`
- `GET` – List all quizzes
- `POST` – Create a new quiz
- `PUT` – Update an existing quiz
- `DELETE` – Delete a quiz

#### Question Resource: `/question`
- `GET` – List all questions
- `POST` – Create a new question
- `PUT` – Update an existing question
- `DELETE` – Delete a question

#### Authentication: `/login`
- `POST` – Authenticate admin and receive token

---

### HATEOAS Support

The client application uses hypermedia controls (`_links`) to find and navigate between resources dynamically, following the HATEOAS principle. Each main functionality in the GUI maps to one or more of these API resources via hypermedia links.


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![PWP_GUI drawio](https://github.com/user-attachments/assets/6166a2ce-5001-4084-8433-51015d026c47)


---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

## Browse Content Screen Workflow 
![1ScreenWorkFlow drawio](https://github.com/user-attachments/assets/6061a641-29d0-43ca-8a04-92d4f7658752)

## Take a Quiz Screen Workflow 
![2ScreenWorkFlow drawio](https://github.com/user-attachments/assets/26bff345-676e-40e9-8f07-d028b850deab)

## Admin Screen Workflow 
![3ScreenWorkFlow drawio](https://github.com/user-attachments/assets/671f58d1-3525-4eff-99dc-08c03b8c361b)

## Category Management Screen Workflow 
![4ScreenWorkFlow drawio](https://github.com/user-attachments/assets/b49cd137-218a-4220-91f0-4b1a85e5f1a4)



## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service

Please, note that if you are deploying your WEB API as instructed in Exercise 3, you do not need to complete this task. 


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

:pencil2: *Write your description here*

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

# Web API production deployment

**NOTE: This section might have significant changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**

Please, note that if you are creating an auxiliary service, you do not need to complete this task. 


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*
![image](https://github.com/user-attachments/assets/ccae7ca2-b235-4076-a1c1-4119ed534300)

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

# Main Components of Quiz API System

| Component | Role & Functionality | Necessity & Alternatives |
|-----------|----------------------|--------------------------|
| **Docker** | Containerization platform that packages the application and its dependencies, ensuring consistent environments across development and production. | **Necessity**: Provides isolation, consistency, and portability.<br>**Alternatives**: Virtual machines |
| **Kubernetes (AKS)** | Container orchestration system managing deployment, scaling, and operations of application containers. | **Necessity**: Automates container management.<br>**Alternatives**: Docker Swarm, Amazon ECS, Google GKE |
| **Gunicorn** | WSGI HTTP server for running Python web applications, serving as the application server. | **Necessity**: Manages worker processes efficiently.<br>**Alternatives**: uWSGI, Waitress. |
| **Supervisor** | Process control system for monitoring and controlling Gunicorn. | **Necessity**: Ensures reliability by monitoring and auto-restarting processes.<br>**Alternatives**: systemd, Docker's restart policies., and Kubernetes actually partly do that for us. |
| **Nginx** | Web server acting as a reverse proxy in front of Gunicorn. | **Necessity**: Efficiently handles HTTP requests, better serve static files<br>**Alternatives**: Apache HTTP Server, Caddy. |
|**Azure Container Registry**| Registry service for storing and managing Docker container images |**Necessity**: store container images <br> **Alternatives** GitHub Container Registry, Docker Hub ...|

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---


## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

Used AI to teach myself how to deploy on Azure.

We used DeepSeek for client design and brainstorming.

For using Hypermedia and Schema in the client we used ChatGPT.

For debugging and designing the ui we used multiple AIs like ChatGPT, DeepSeek and Claude.

---

### References  
- **Client Design**: DeepSeek (2024). Architectural brainstorming. [https://deepseek.com]  
- **Hypermedia/Schema**: ChatGPT (OpenAI, 2024). Implementation guidance. [https://chat.openai.com]  
- **Debugging/UI**: Multi-AI collaboration (ChatGPT, DeepSeek, Claude, 2024).  

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Deployment and document| An Vu| 600 minutes| 
|Client Implementation and Testing|Bharathi Sekar|6 hours| 
|Client Design, Description and Testing | Chamudi Vidanagama | 6 hours| 
|||| 
|||| 