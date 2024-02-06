# Interview Notes

## Dmitrii Toksaitov (Teacher)

* What is the product?

  The product is an Online Judge System.

* What is the core functionality of the system?

  - The system should allow users of different roles to register/authenticate.
  - The system should allow users to create coding problems.
  - The system should allow users to submit solutions to created problems.
  - The system should evaluate submissions and report results.

* What is the target audience/environment?

  The system is deployed for personal use by instructors of programming courses at a university.

* What is the type of application (mobile, web, ...)?

  Web

* What roles should be supported by the system?

  - Teacher
  - Student

* What role will you have in that system?

  - Teacher

* How will users be assigned roles?

  - The first account should be an administrative account.
  - All other accounts are student accounts by default.

* Should teachers be allowed to make submissions?

  Yes

* What should a teacher be able to do?

  - The teacher should be able to bulk register student accounts.
  - The teacher should be able to manage problems.
  - The teacher should be able to make submissions and see their outcomes.
  - The teacher should be able to view student submissions and their outcomes.

* What should a student be able to do?

  - The students should be able to register their accounts.
  - The students should be able to make submissions and see their outcomes.

* What is the expected timeline of the project?

We would like to get the first deployed version before the beginning of the next academic year. Before the next semester, we would like to deliver a proof of concept/the first prototype to analyze and refine requirements again.

* What technology should be used to build, deploy, and run the system?

As a user, I don't have many preferences here, but it would be nice if I can start the system on most modern OSes without installation.

* What are the security/reliability considerations?

  - Isolation is required to run submissions in a sandboxed environment.
  - The system should be able to handle submissions from all students (up to 100) of the classes conducted at the university running on a modern PC.

* What should be the UI/UX considerations?

  - The design should be simple and minimalistic with a focus on information.
  - It should work well on a desktop computer.