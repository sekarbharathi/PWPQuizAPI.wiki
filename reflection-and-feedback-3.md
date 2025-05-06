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


Chamudi Vidanagama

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

**Enhanced Quiz Analytics**

In the future, we’d like to build more detailed analytics into the API to help users and educators track performance over time. Features like average quiz scores, accuracy rates, and time taken per quiz could offer valuable insights into learning habits. This would help users identify whether they’re doing well and which areas need more practice. It could also be useful for educators to spot trends or common problem areas across different topics.

**Timer Functionality and Quiz Modes**

Adding support for timed quizzes and different quiz modes would make the API much more engaging and useful. For example, a “practice mode” could let users focus on learning without time pressure, while an “exam mode” could simulate real test conditions with a countdown timer and stricter rules. This flexibility would let users choose how they want to learn whether casually or in a more structured way.

**Rate Limiting and Throttling**

To make the API more secure and stable specially if it’s exposed to public or third-party use, we plan to implement rate limiting and throttling. This means setting limits on how many requests a user can make within a certain timeframe. It would help protect the server from being overwhelmed, reduce misuse, and make sure that all users get fair access without performance issues.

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

As we look back on the project, there are several things we would do differently based on both the feedback we received and our own reflections during development. There were some areas that could have been improved with better planning and a deeper understanding of the API design principles.

**Plan Relationships and Domain Concepts More Carefully**

One big takeaway is that we should have spent more time clearly defining the main concepts in the API, especially the relationships between quizzes, questions, categories, and answers at the very beginning. These were not always well explained in our documentation or diagrams at first, and this made some parts of the API harder to follow. But once we clarify those, we were able to continue without further issues. If we started over, we would clarify these concepts early on and make sure the database and API reflect them consistently.

**Maintain Project Structure and Code Cleanliness**

We learned the importance of organizing the project structure better. For example, including unnecessary files like __pycache__, the virtual environment, and SQLite database in version control cluttered the repo. Next time, we’d set up a proper .gitignore early on and organize our app code into dedicated folders for views, models, and resources to improve clarity and maintainability.

**Testing**

Some of our tests didn’t run correctly from the root folder, and our hypermedia coverage in testing was minimal at first. As we did it again, we made sure our tests are easy to execute in any environment.

**Invest More Time in API Documentation and Client Usability**

While our documentation was mostly complete, we missed a few details like proper parameter grouping and coverage of some response codes (e.g., 415 Unsupported Media Type). Also, some of the diagrams and descriptions of the API's usage could have been clearer specially in terms of how real clients would use it and what services it interacts with. We now realize the importance of writing documentation with the end user in mind.

**Design Hypermedia From the Start**

Hypermedia support was something we added a bit late in the process. Because of that, our implementation ended up with mostly one-way links, and lacked things like method hints or schema details for POST or PUT actions. Looking back, designing our state transitions, custom link relations, and backwards navigation at the beginning would have helped make the hypermedia layer more complete and easier to implement.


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

One of the hardest parts of the project was adding hypermedia links in a clear and consistent way. It took time to understand how to connect different actions and decide where links should go, especially for methods like POST and DELETE. It was also a bit confusing at times to manage the relationships between quizzes, questions, and categories. We had to make a few changes along the way to get things working properly.

The easier parts were setting up the basic API structure and creating the main CRUD functions. Once the base was ready, it was more straightforward to build on top of it. Tools like schema validation and authentication also helped us a lot.

Overall, even though some parts were tricky, we learned a lot about how to design and build a real API. The challenges helped us improve our problem-solving skills and understand how important planning and consistency are in development.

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

Overall, the course was helpful and well-organized. Breaking the project into 6 deliverables made the workload more manageable, and getting feedback after each part was very useful. It helped us improve step by step instead of rushing everything at the end.

The 4 exercise sessions were also helpful in understanding the key concepts and applying them to the project. However, some exercises were quite hard to follow and required a lot of reading and setup before we could actually start doing the tasks. This made them feel a bit overwhelming at times.

Another small issue was that we had limited access to the same CSC virtual machines, and the time limits made it hard to finish things smoothly. Maybe giving more flexibility or access to other environments could help.

Still, the structure of the course and the chance to get feedback often were great. Those are things that should definitely stay the same in future versions of the course.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

ChatGPT was used to rephrase text and improve grammar.

## Resources allocation
|**Task** |**Estimated time**|
|:------: |:----------------:|
|Completing the Reflection and Feedback|60 minutes|| 
|||| 
|||| 
|||| 
|||| 
