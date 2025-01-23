
AAA
  * Authentication, Authorizing, Accounting

---

Authentication
  * Identification: Users and processes acting on behalf of users provide information
  * Verification Authentication system verifies who they say they are

Means of Authentication
  * Something you know
  * Something you have
  * Something you are

Assurance levels of Authentication
  * Levels go from 1 (little to no confidence in displayed identity) to 4 (very high confidence in displayed identity)
  * According to **NIST** (**N**ational **I**nstitute of **S**tandards and **T**echnology), the best solutions of fingerprint / facial recognition have error rates of 1.9%

Password Authentication Requirements
  * Enforce Password Complexity
  * Prohibit Password Reuse
  * Store hashed passwords
  * Prevent multiple password attempts

---

Authorization
  * Authentication is authentication you to a specific service, Authorization determines which things you can access once your authenticated

Types of Access to Resources
  * Remember: Least privilege!
  * Remember: Separate privileges!
  * Read, Write, Modify, Execute, List Contents, Special Permissions

Basic elements of access control
  * Subject
    * An entity capable of accessing objects
    * Three classes: Owner, Group World
  * Object
    * A resource to which access is controlled
  * Access right
    * Describes the ways in which the subject may access the object

Access Control Policies
  * DAC (Discretionary Access Control)
    * Owners of resources control who / how can access
    * Can be assigned based on owner / group / others
  * RBAC (Role Based Access Control)
    * Subjects are assigned roles which determine what / how they can access
  * ABAC (Attribute Based Access Control)
    * Subjects and Objects are assigned attributes which, when combined, control what / how they can access
  * MAC (Mandatory Access Control)
    * Access is created / maintained by higher ups
---

Accounting
  * Logs system time, data sent / received, etc
  * Used for authorization control, billing, trend analysis, resource utilization, capacity planning activities
  * Protocol such as RADIUS, TACACS+, Kerberos