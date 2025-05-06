# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



:pencil2: *Write the name of the student that wrote this section*

**Bharathi Sekar**

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---



:pencil2: *Write here your text*

**Enhanced Query Parameter Support:**

Currently, the API only supports a limited set of query parameters. To make it more user-friendly and efficient, advanced filtering options such as ?category=math&difficulty=easy can be implemented. This allows users to retrieve specific subsets of data without the need for client-side filtering, reducing the amount of data transferred and improving the responsiveness of the client application.

**Admin Access Control for Destructive Operations:**

To strengthen security, destructive operations like DELETE and PUT should be restricted to high-level administrators and only allowed after explicit approval. Meanwhile, standard admins can be granted read-only access along with limited POST permissions. This approach minimizes the risk of accidental or unauthorized changes, protecting critical data while still allowing lower-level users to contribute within defined boundaries.

**Bulk CRUD Operations:**

Implementing API endpoints that support bulk CRUD (Create, Read, Update, Delete) operations for updating and deleting multiple categories—can significantly improve the efficiency of administrative tasks. Bulk operations reduce the number of API calls needed, lower server load, and make the system more scalable, especially when managing large volumes of content.

**Client with Quiz History**

To enhance engagement and learning continuity, the client application can indicate whether a user has previously taken a quiz. Display a “Completed” badge or visual cue to quickly show progress. Maintain a record of quiz attempts in the user’s profile for progress tracking. Optionally show previous scores when retaking a quiz to help users . It helps users avoid repeating, assess their improvement and gives them a clear view of their learning journey. Expand this by storing history server-side via a new endpoint (e.g., GET /users/{id}/attempts) and adding gamification.


---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2: *Write here your text*

Several key improvements would be made to enhance design consistency, development efficiency, and maintainability.

One major lesson learned was implementing the API first and then adding hypermedia later, which proved challenging. A better approach would be to design both the core functionality and hypermedia elements simultaneously. Integrating HATEOAS from the beginning ensures that links and relationships are fundamental to the API structure rather than fitted for the API, reducing refactoring efforts and improving consistency.

Another area for improvement is the standardization of API endpoints. The current implementation uses varying route formats, leading to confusion during development and consumption. Adopting a consistent naming convention such as pluralized resource nouns, uniform path parameters, and predictable nested routes—would make the API more intuitive and easier to use.

Additionally, error handling could be more structured if designed early with a standardized response format. Including hypermedia links in error responses would further enhance usability by guiding clients toward valid actions.

Instead of varying response formats (raw data in some endpoints, hypermedia in others), adopting a uniform wrapper (e.g., { data: {}, links: {} }) from day one would simplify client-side parsing. This consistency reduces conditional logic in the client and makes error handling predictable.

For a quiz API, using straightforward, domain-specific link relations (e.g., next-question, submit-answer) instead of generic terms (like self, next) would make the API more intuitive. Clients could hardcode these relations without complex parsing logic.

The project’s file structure was another area for improvement. Initially, we didn’t follow a standard format. Then as we restructured the project we placed app related files in app.py, database in database which caused import issues, especially when running tests from the root folder.  Later restructuring helped, but adopting a modular design from the start (e.g., separating routes, models, and services into dedicated directories) would have prevented these issues. A well-organized structure would have made testing simpler and the codebase more maintainable.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: *Write here your text*

The easiest parts of the project were designing the database and implementing the core API. The database schema was straightforward to model, with clear relationships between entities like categories, quizzes, and questions. Similarly, building the initial API endpoints using Flask-RESTful felt easy once the REST principles were understood.

The most difficult aspects were implementing hypermedia (HATEOAS) and developing the client to consume it effectively. Since I had no prior experience with hypermedia, grasping concepts like dynamic link generation and state transitions took significant effort. The client-side implementation was particularly challenging—working with schemas and dynamically processing hypermedia links required rewriting much of the initial static API consumption logic. 

Despite these hurdles, the project was invaluable in helping me understand modern API standards. I now recognize how hypermedia makes APIs more discoverable and flexible, even if it introduces initial complexity. Ultimately, overcoming these difficulties gave me deeper insight into RESTful design beyond basic CRUD operations.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2: *Write here your text*

Completing exercises before project deliverables was extremely helpful. Since topics like hypermedia and API documentation were new to me, practicing them in smaller tasks first made the project requirements much clearer.

Applying concepts like RESTful design, hypermedia (HATEOAS), and client integration in a practical setting is something I wouldn’t have learned as deeply through theory alone.

However, we did face some challenges with resource accessibility. Some exercises relied on CSC which wasn't equally available to all students, and the VM environment proved problematic due to limited resources and time constrain. Our team struggled with the deploying the API on VM and was actively working on it, but it was deleted due to time constraints, forcing us to start over. 

These technical hurdles created unnecessary difficulties in what was otherwise an extremely valuable learning experience. With more reliable or alternative platforms for all students to practice on, the course could be even more effective while maintaining its excellent practical focus.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

Used ChatGPT to paraphrase and grammar check my content.

---

## Resources allocation
|**Task** |**Estimated time**|
|:------: |:----------------:|
|Reflection and Feedback| 45 Minutes|| 
|||| 
|||| 
|||| 
|||| 
