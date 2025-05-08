# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|Resource Name 1       |              |                      |                      |             |
|Resource Name 2       |              |                      |                      |             |

| Resource name           | Resource url                                                                 | Resource description                                                 | Supported Methods      | Implemented | Notes                                                  |
|------------------------|------------------------------------------------------------------------------|----------------------------------------------------------------------|------------------------|-------------|--------------------------------------------------------|
| Categories             | /category                                                                    | List all categories or create new                                   | GET, POST              | Yes         |                                                        |
| Category               | /category/<category:category>                                                | Manage specific category (uses name, not ID)                         | GET, PUT, DELETE       | Yes         |                                                        |
| Quizzes                | /quiz                                                                         | List all quizzes or create new                                       | GET, POST              | Yes         |                                                        |
|                        | /quiz/<quiz:quiz>                                                             | Manage specific quiz (uses UUID)                                     | GET, PUT, DELETE       | Yes         |                                                        |
| Category Quizzes       | /category/<category:category>/quizzes                                        | Get quizzes belonging to a specific category                         | GET                    | Yes         |                                                        |
| Questions              | /question                                                                     | List all questions or create new                                     | GET, POST              | Yes         |                                                        |
|                        | /question/<question:question>                                                | Manage specific question (uses UUID)                                 | GET, PUT, DELETE       | Yes         |                                                        |
| Quiz Questions         | /quiz/<quiz:quiz>/questions                                                  | Get all questions for a specific quiz                                | GET                    | Yes         |                                                        |
| Filtered Questions     | /category/<category_str:category_name>/quiz/<quiz_str:quiz_name>/questions   | Get filtered questions by complexity or add new questions to quiz    | GET, POST              | Yes         | Supports query params question_count and complex_level |
| All Quiz Questions     | /category/<category_str:category_name>/quiz/<quiz_str:quiz_name>/all         | Get all questions from a specific quiz in a category                 | GET                    | Yes         |                                                        |
| Authentication         | /login                                                                        | User authentication                                                  | POST                   | Yes         |                                                        |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: we faced an issue when running tests. The problem was due to a missing __init__.py file in the test directory, which caused Python not to recognize the folder as a package. After adding the __init__.py file, the tests worked as expected.

The pylint tool also help us comply to python coding standard by identifying issues such as extra whitespaces, long lines.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>


</details>

---

Our API comply to REST principles: Addressability, Uniform Interface, and Statelessness. Here is detail how they are conformed:

#### **1. Addressability**
Each resource in the API has a meaningful URL that allows clients to interact with the entities. Every quiz, category and question can be accessed with a structured endpoints:

Example: To get a specific quiz by ID: `\GET /quiz/unique_id

#### **2. Uniform Interface**
Our API enforces a consistent format across all resources. Each request identifies a resource using a uniform resource identifier (URI), ensuring clients have all necessary information to retrieve or modify it.

Example: 
Our resource can be identify by it's id, i.e. `\POST /category/unique_id , the request identify our resource with unique id.
The user can access all catagories by, `\GET /category` to get all information of all categories and act on resources further if needed.

#### **3. Statelessness**
Each request is independent and contains all the necessary information. The server does not store client state.

Example:  
- Authentication is handled via JWT, requiring the client to send a token with each request:  
  ```json
  {
    "Authorization": "Bearer <token>"
  }
---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>



</details>

---

**CategoryConverter**

Converts URL-encoded category names → Category object.

Checks if category exists (404 if not).

Used in: /category/<category:name>, /category/<category:name>/quizzes.

**QuizConverter**

Validates UUID format & fetches Quiz object.

Used in: /quiz/<quiz:id>, /quiz/<quiz:id>/questions.

**QuestionConverter**

Validates question ID → Question object.

Used in: /question/<question:id>.

**ComplexityConverter**

Ensures complexity is easy|medium|hard.

Used in filtered questions endpoint.

**QuizNameConverter & CategoryStrConverter**

Handles URL-encoded strings (no DB lookup).

Used in endpoints like /category/<category_str:name>/quiz/<quiz_str:name>.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

Our API uses the `jsonschema` library to validate incoming JSON data against predefined schemas. We've defined schemas for:

1. **Login Schema**: Validates that login requests include both username and password fields
2. **Category Schema**: Ensures category creation/updates include the required name field
3. **Quiz Schema**: Validates that quiz data includes name and category_id fields
4. **Question Schema**: Ensures questions have statement, complexity level, quiz ID, and options

Schema validation helps prevent malformed data from corrupting our database and provides clear error messages to API consumers when their requests don't meet the requirements.


---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

Our API implements caching using Flask-Caching to improve performance for frequently accessed resources. 

1. **GET /category** 
 - Categories rarely change, making them ideal for caching
 - Cache is manually invalidated when categories are created, updated, or deleted

2. **GET /quiz**
 - Quiz lists are frequently accessed but don't change often
 - Cache is manually invalidated when quizzes are created, updated, or deleted


The cache is automatically cleared when the related resources are modified through POST, PUT, or DELETE operations, ensuring users always see up-to-date information.



---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>


</details>

---

The API uses **JWT (JSON Web Token)** for authentication. When a user logs in with valid credentials (username & password), the API generates a **JWT token**, which is then used to access protected resources.

| Resource  | Authentication Required? | Reason |
|-----------|-------------------------|--------|
| Login (`/login`) |  No | Open to all users |
| Get categories/quizzes/questions |  No | Read access is public |
| Create, update, delete categories/quizzes/questions |  Yes (Admin only) | Prevents unauthorized changes |

Currently the authentication is only for the admin, so we don't have plan to distribute the API key for users.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

We provided our database schema, including tables and required API routes.

Initially, we implemented the GET method for fetching data.

We then used ChatGPT to refine and optimize our implementation.

AI helped debug errors, improve query efficiency, and enhance response handling.

Used Deepseek for updating Docstrings.

Used ChatGPT for testing script.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation|An Vu|90 minutes| 
|API Implementation|Bharathi Sekar|3 Hours| 
|API Implementation|Chamudi Vidanagama|3 Hours| 
|||| 


