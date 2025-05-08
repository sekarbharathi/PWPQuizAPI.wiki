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

:pencil2: The Quiz API is a tool for managing and using quizzes in a structured way. It provides functionalities to query, update, and manage quizzes within the system. The API structure the quiz into categories, each containing multiple quizzes, which in turn consist of multiple questions with associated answer choices and correct answers.

The API allows normal users to access and take quizzes, while authorized users can view, create, update, and delete categories, quizzes and questions. Authentication for authorized users will be implemented using JWT (JSON Web Tokens) to securely manage access control.

### Motivation
Quizzes are an effective tool for learning, allowing users to test and reinforce their knowledge. This API is designed to foster active learning by providing quizzes across various topics and ensuring efficient management of quizzes. Key motivations include:

* Quizzes are categorized by topic and difficulty level, helping users find relevant content based on their interests and knowledge level.


* The API provides an easy way to access quizzes and update quiz data, ensuring seamless interaction for both users and administrators.

#### Relation Between Questions and Quizzes

A quiz is a collection of questions that are designed to assess a user’s knowledge on a specific topic or category. Each quiz may have multiple questions, and each question has several possible answer choices. Users can interact with these questions by selecting one or more answers, and the system verifies if the selected answer is correct or not.

### Structure of the Quiz API

**Questions:** Each quiz consists of a set of questions that are related to a specific topic within the quiz’s category.


**Quizzes:** A quiz is a collection of questions within a category. Multiple quizzes can exist under a single category to cover different aspects of the same topic.


**Categories:** Categories play a crucial role in organizing quizzes by their topics, such as Science, History, or Geography. They help users select quizzes that match their interests and knowledge level. Categories can also define the difficulty level (easy, medium, hard), making it easier for users to pick quizzes according to their learning needs.


**Categorization:** Quizzes are grouped under categories, helping users quickly find quizzes relevant to their interests.


**Difficulty Levels:** Categories can also include quizzes of different difficulty levels to cater to a range of users, from easy to hard.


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

:pencil2: The Quiz API is designed for managing quizzes and their associated categories.

### Quiz Category
All quizzes are assigned to one or more categories based on their subject matter.

#### Attributes:
- **Name**: The title of the category (e.g., "Programmable Web Project", "Mobile Computing").

#### Relationships:
- A **category** can contain one or more **quizzes**.
- A **quiz** can belong to one or more **categories**.

### Quiz
A quiz consists of multiple-choice questions that assess a user's knowledge.

#### Attributes:
- **Title**: The name of the quiz.
- **Description**: A brief explanation of the quiz topic.

#### Relationships:
- A **quiz** belongs to one or more **categories**.
- A **quiz** contains one or more **questions**.

### Question
A question is an item in a quiz designed to evaluate a user's understanding of a specific topic.

#### Attributes:
- **Text**: The question statement.
- **Difficulty Level**: Specifies the complexity of the question (can be easy,medium,hard ).

#### Relationships:
- A **question** belongs to one or more **quizzes**.
- A **question** have more than 2 answers (option).
- A **question** can have 1 or more correct answers (option).

### Option (Answer)
Each question has multiple answer choices, with at least one correct option.

#### Attributes:
- **Text**: The answer choice statement.
- **Is Correct**: A boolean value indicating whether the choice is correct.

#### Relationships:
- An **answer choice** is associated with a single **question**.



![APIChart](https://github.com/user-attachments/assets/462c381f-3651-4045-a33a-edc60b04447c)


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

:pencil2: The Quiz API can be utilized by various clients and services to achieve specific functionalities within a larger learning system.
### Client: Web Application
A web application designed for users serves as a client for accessing the Quiz API.

#### Functionality

Allows users to browse quiz categories and take quizzes.

Provides an interactive interface for selecting quizzes based on topics or difficulty levels.

Displays quiz questions along with multiple answer choices and correct answers where applicable.

#### API Usage

Queries the API to retrieve structured quiz categories, each containing multiple quizzes.

Fetches quiz data, including questions and associated answer choices, for display.

Ensures users can only access quizzes based on API-defined accessibility settings.

### Service: Quiz Generating System

The Quiz Recommendation System is a machine-to-machine service that automatically fetches quizzes from the Quiz API based on user preferences defined by another system (like a learning management system, mobile app, or external platform). This service helps tailor quiz recommendations based on the user’s performance, interests, and progress.

#### Functionality

The external system (e.g., learning app) tracks user preferences such as:

* Quiz categories (e.g., Math, History)

* Difficulty levels (e.g., Easy, Hard)

* User progress (e.g., quizzes already attempted, scores)

The Quiz Recommendation System queries the Quiz API to fetch quizzes that match these preferences.

The system automatically synchronizes with the Quiz API to get the latest available quizzes.

Once quizzes are fetched, the system sends the recommended quizzes back to the external system for display to the user.

#### API Usage

External System sends user preferences (categories, difficulty levels) to the Quiz Recommendation System.

The Quiz Recommendation System queries the Quiz API based on these preferences to retrieve relevant quizzes.

The system fetches quiz data (questions, options, difficulty, etc.) from the Quiz API.

The Quiz API sends back the matching quizzes.

The Recommendation System returns the fetched quizzes to the external system (e.g., learning app), which displays them to the user.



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


### Trivia API

The Open Trivia Database API is a free REST API that provides a vast collection of trivia questions across various topics. It allows users to fetch questions by category and difficulty, making it similar to the functionality we intend to offer with our Quiz API.

### Documentation
https://opentdb.com/api_config.php

### API Type
The API supports only HTTP GET requests for retrieving quiz data.

### API endpoint
#### Basic Request (10 Questions):
https://opentdb.com/api.php?amount=10

#### Fetch 10 Questions from Science Category:
https://opentdb.com/api.php?amount=10&category=17

#### Fetch 10 Questions from Science Category:
https://opentdb.com/api.php?amount=5&difficulty=hard

#### Functionality

Retrieve Trivia Questions: Fetch trivia questions by specifying the number of questions (amount parameter).

Filter by Category: Select questions from a specific category using the category parameter.

Filter by Difficulty: Choose difficulty levels (easy, medium, hard) using the difficulty parameter.

Multiple-choice and True/False Questions: Supports both multiple-choice and true/false questions.

#### Example Client

Website https://quizapp.yashshrestha.net/

This is a simple JavaScript Quiz App that fetches questions from the Open Trivia Database API, allowing users to select quiz categories, difficulty levels, and view their score at the end.

Features:


Users can choose a quiz category.


Users can select the difficulty (easy, medium, hard).


Users can navigate through questions using "Next" and "Previous" buttons.


After answering, if the user answers incorrectly, the correct answer is shown.


Users cannot move to the next question without selecting an answer.


At the end of the quiz, the user sees their total score.


### QuizAPI

The QuizAPI provides access to a range of quiz-related data, including quiz questions, categories, types, and difficulty levels. It allows users to integrate quizzes into applications and interact with them via API requests. It supports multiple question formats, including multiple-choice and true/false, making it versatile for various quiz applications.

### Documentation
https://quizapi.io/docs/1.0/overview

### API Type
Quiz API is a simple HTTP REST API for technical quizzes

### API endpoint

#### Main endpoint

Questions endpoint

/api/v1/questions - returns a specific number of questions for a specific category and difficulty.

#### Helper endpoints

Tags endpoint

/api/v1/tags - returns all available tags. This is how most questions are organized.

Categories endpoint

/api/v1/categories - returns all available categories.

### Example for a question with a specific category and a sepcific difficulty

curl https://quizapi.io/api/v1/questions -G \
-d apiKey=YOUR_API_KEY \
-d limit=10 \
-d category=Linux \
-d difficulty=easy

### Funtionality

Retrieve Quiz Questions: Allows you to fetch a set of questions with specific parameters like category, difficulty, and question type.

Filter by Category: Allows the selection of quiz questions based on category (e.g., Science, General Knowledge).

Filter by Difficulty: Filters quiz questions by difficulty (easy, medium, hard).

Retrieve Tags: Fetches tags to categorize questions by specific themes or topics.

#### Example Client

Website - https://mernfirst.luckytaorem.epizy.com/

This is a web app built using JavaScript that integrates with the QuizAPI. It allows users to select quiz categories, difficulty levels, and fetch questions to complete the quiz. After finishing, users can view their score.

Features:

Users can choose quiz categories

The quiz contains a total of 10 questions related to the selected category

The quiz only includes multiple-choice questions

Points will not be deducted for incorrect answers.

Users cannot reattempt questions once they have been answered.

The quiz has a time limit of 15 seconds per question.

Un-attempted questions will receive 0 points.

Users can start the quiz by clicking the Start Button after selecting the category.

Total points are displayed at the end of the quiz.

Progress is lost if the page is refreshed.


AI Usage - Used ChatGPT for redefining and formatting our content.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Initilize Git|An Vu|30 minutes| 
|Rough API describe,overall idea |An Vu|90 minutes| 
|Overview|Bharathi Sekar|30 minutes| 
|Main Concepts and relations|Bharathi Sekar|30 minutes|
|Related Work, API Uses|Bharathi Sekar|50 minutes|
|Overview|Chamudi Vidanagama|30 minutes| 
|Main Concepts and relations, Diagram|Chamudi Vidanagama|30 minutes| 
|Related Work, API Uses|Chamudi Vidanagama|50 minutes|
