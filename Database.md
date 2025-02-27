# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
||||||| 
||||||| 
||||||| 

:pencil2: *Do not forget to include a diagram presenting the relations*

## Database Design

### Database Models
The Quiz API database consists of several related models that store quiz-related data in a structured manner. Below is an overview of each model and its attributes.

#### **Category**
A category is a classification for quizzes, grouping them based on topic and difficulty.

| **Attribute** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
|--------------|---------|----------------|----------------|-----------------|--------|
| category_id | Integer | Primary Key | Unique identifier for each category | Unique | Primary Key |
| name | String | Unique, Not Null | Title of the category (e.g., "Science", "History") | Unique | - |


#### **Quiz**
A quiz consists of a set of questions that belong to a particular category.

| **Attribute** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
|--------------|---------|----------------|----------------|-----------------|--------|
| quiz_id | Integer | Primary Key | Unique identifier for each quiz | Unique | Primary Key |
| unique_id | String(36) | Unique, Not Null | Universally Unique Identifier (UUID) for the quiz | Unique, Default: generated UUID | Surrogate Key |
| name | String | Not Null | Name of the quiz | - | - |
| description | Text | - | A brief explanation of the quiz topic | - | - |

#### **Junction Table: quiz_category**
This table manages the many-to-many relationship between quizzes and categories.

| **Attribute** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
|--------------|---------|----------------|----------------|-----------------|--------|
| quiz_id | Integer | Foreign Key | Links to the Quiz table | - | Composite Primary Key, Foreign Key to Quiz(quiz_id) |
| category_id | Integer | Foreign Key | Links to the Category table | - | Composite Primary Key, Foreign Key to Category(category_id) |
| unique_id | String(36) | Unique, Not Null | Universally Unique Identifier (UUID) | Unique, Default: generated UUID | Surrogate Key |

#### **Question**
A question belongs to one or more quizzes and contains multiple-choice answers.

| **Attribute** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
|--------------|---------|----------------|----------------|-----------------|--------|
| question_id | Integer | Primary Key | Unique identifier for each question | Unique | Primary Key |
| unique_id | String(36) | Unique, Not Null | Universally Unique Identifier (UUID) for the question | Unique, Default: generated UUID | Surrogate Key |
| question_statement | Text | Not Null | The question statement | - | - |
| complex_level | String | Enum('easy', 'medium', 'hard') | Specifies the complexity of the question | - | - |

#### **Junction Table: quiz_question**
This table manages the many-to-many relationship between quizzes and questions.

| **Attribute** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
|--------------|---------|----------------|----------------|-----------------|--------|
| quiz_id | Integer | Foreign Key | Links to the Quiz table | - | Composite Primary Key, Foreign Key to Quiz(quiz_id) |
| question_id | Integer | Foreign Key | Links to the Question table | - | Composite Primary Key, Foreign Key to Question(question_id) |
| unique_id | String(36) | Unique, Not Null | Universally Unique Identifier (UUID) | Unique, Default: generated UUID | Surrogate Key |

#### **Option**
Each question has multiple possible answers, of which one or more may be correct.

| **Attribute** | **Type** | **Restrictions** | **Description** | **Characteristics** | **Links** |
|--------------|---------|----------------|----------------|-----------------|--------|
| option_id | Integer | Primary Key | Unique identifier for each answer choice | Unique | Primary Key |
| unique_id | String(36) | Unique, Not Null | Universally Unique Identifier (UUID) for the option | Unique, Default: generated UUID | Surrogate Key |
| question_id | Integer | Foreign Key | Reference to the question it belongs to | - | Foreign Key to Question(question_id) |
| option_statement | Text | Not Null | The answer choice text | - | - |
| is_correct | Boolean | Default False | Indicates whether this answer is correct | - | - |

![quizapi_db](https://github.com/user-attachments/assets/2a7aee3e-fee4-4cf9-9766-1684fe5a1102)
*Figure 1: Quiz API Database.*
---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI

**ChatGPT**

Used to refine and debug our code.

Used for coding many to many relationship junction table.

Used for populating the database with sample data.

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation|An Vu|60 minutes| 
|Implementation|Bharathi|2 Hours| 
|Implementation|Chamudi|2 Hours| 
|Readme|Bharathi|30 minutes| 
|Readme|Chamudi|30 minutes| 