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
| User | A general user account in CRAM-NET (userID, name, username, password) with basic login, logout, and profile actions.  | Avoids duplicating login, authentication, and profile code across both students and teachers. |
| Student |A student user (studentID, gradeLevel, section, taskList) who manages personal tasks and checks priority lists.  | Separates student-specific task tracking and status updates from teacher and general account features. |
| Teacher |A teacher user (teacherID, subjectHandled, sectionHandled, assessmentList) who creates and manages assessments.  |  Separates assessment creation, editing, and deletion permissions so only teachers manage class assessments.|
| AcademicTask | An academic requirement (taskID, taskName, subject, dueDate, assessmentType, importance, completionStatus). | Centralizes all assessment details and completion states in one structured record instead of scattered notes or chats. |
| PriorityManager | The scheduling/ranking component (priorityLevel, urgencyLevel, daysRemaining, prioritizedTaskList) that scores and orders tasks. | Automates urgency calculation, overdue detection, and priority ranking so students do not have to sort tasks manually. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
|  |  |
|  |  |
|  |  |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.
