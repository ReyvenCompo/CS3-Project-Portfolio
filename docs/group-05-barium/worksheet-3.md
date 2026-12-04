# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| User | Anyone with a CRAM-NET account (userID, name, username, password).  | Handles basic login, logout, and profile details in one place for both students and teachers. |
| Student |A student user (studentID, gradeLevel, section, taskList).  |Lets students track their own requirements, update progress, and check prioritized tasks. |
| Teacher |A teacher user (teacherID, subjectHandled, sectionHandled, assessmentList).  | Lets teachers post, edit, and manage class assessments separately from student accounts.|
| AcademicTask | An academic requirement (taskID, taskName, subject, dueDate, assessmentType, importance, completionStatus). | Keeps all task details, deadlines, and completion statuses organized in one record. |
| PriorityManager | The system part that evaluates and ranks tasks (priorityLevel, urgencyLevel, daysRemaining, prioritizedTaskList). |Automatically sorts tasks by deadline and importance and flags overdue work so students know what to do first. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
|User --> Student (Inheritance)  |Student, which is a child class of User, inherits common account information and functions from it.   |
|User --> Teacher (Inheritance)  |Teacher, which is a child class of User, inherits common account information and functions while adding teacher specific responsibilities.   |
|Teacher --> AcademicTask (Association, 1 to 0..*) | A Teacher creates, posts, and updates zero or more AcademicTask records (assessmentList) with details like subject, due date, and importance. |
|Student --> AcademicTask (Association, 1 to 0..*)| A Student views, tracks, and updates the completionStatus of zero or more AcademicTask items in their taskList. |
|PriorityManager --> AcademicTask (Association, 1 to 0..*)| PriorityManager reads AcademicTask details (dueDate, importance, completionStatus) to compute daysRemaining, urgencyLevel, and priorityLevel and flag overdue work. |
|Student --> PriorityManager (Association, 1 to 1)| A Student interacts with PriorityManager to access their prioritizedTaskList and check upcoming, urgent, completed, and overdue tasks. |

#### C. Overall Design Explanation

The system, CRAM-NET, allows students to manage their academic requirements in one platform. Teachers are able to create and manage academic tasks. On the other hands, students are able to view, track, and complete them. The PriorityManager automatically organizes tasks based on the tasks deadlines and importance, helping students prevent missing deadlines and prioritize their most urgent requirements.
