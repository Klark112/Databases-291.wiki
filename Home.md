Welcome to the Databases-291 wiki!
CMPUT 291 Fa17 - FILE AND DATABASE MANAGEMENT Combined LAB LEC Fa17
Assignment 1 Spec
CMPUT 291 - Fall 2017
Assignment One
(group assignment)
Due date: Sept 27, 5pm (submission details)

Clarifications:

None at this time.
Introduction

The goal of this assignment is to reinforce the concepts of database design using Entity-Relationship (ER) model and mapping an ER model into a relational model. This assignment has two parts.

Part I - Modeling

You are starting an in-town delivery service in Edmonton, and you are in charge of designing and administering the database. Given the database specification below, your job is to turn the specification into an ER diagram. You are using dia (see documentation for dia) to draw your ER diagram. Your notation must be consistent with the notation used in this course (meaning the course notes and the Lewis-Bernsterin-Kifer book).

You will be working in groups of 2-3; group members must be all registered in the course but they may not be all in the same lecture or lab section. Your ER diagram should capture all the information and constraints in the specification, but at the same time be minimal, meaning redundant entities, relationships, attributes and constraints should be avoided.

Database Specification

Each store has a unique store id, a name, a phone, and an address. Each customer has a name, a unique phone, and an address. Each product has a upc, a name, a unit and a category. There are a set of categories (such as dairy, frozen food, meat, etc.) and each category has an id and a name. Each product belongs to a category. Each store carries a set of products; for each product a store carries, there is a quantity and a price per unit. Customers can place orders. Each order is placed by a customer and has a unique order number, an order date, a delivery address (which can be different than the customer address), and one or more items being ordered.Each item in an order is associated to a product and a store, and for each such item, a quantity (or weight), and a price per unit that is charged is given.

Each delivery has a unique tracking number and includes one or more orders and for each order that it includes, a pick up and a drop off date and time is given. Each delivery is assigned to a driver. Each driver has a unique plate number, a name, and a phone. For each order, a review is sometimes written. Each review is associated to an order and includes a unique review id, a date and a text.

Part II - Mapping

Map the following ER diagram into relational tables using the rules discussed in class. Give the complete CREATE TABLE commands for each necessary table including attribute names, their domains/types and all possible constraints. Use your common sense to choose a domain for each attribute.




(The dia file is also here)

Deliverables

Submit a single document for your group. The submitted document is expected to have the following pieces:

For Part I, (1) one ER diagram for each group member prepared individually and commented on by another member of the group, (2) one ER diagram prepared as a group possibly more comprehensive or accurate than the individually prepared diagrams.
For Part II, the relations (CREATE TABLE statements) obtained when mapping the given ER-model in Part II to the Relational model. Only one mapping should be submitted for the whole group.
The delivered hard-copy of the ER model should be produced with the 'dia' tool available in the lab machines. (Here is a link to Windows and Mac versions of dia- you may use it, but at your own risk.) You must use the same notation used in the course (the notes and the textbook). The hard-copy of your CREATE TABLE statements must be typed.
If you are making any assumptions in your modeling or mapping, state them clearly in your submission; note that your assumptions cannot violate the specification given here and any possible clarification posted later on top of this page or the course forums.  Acknowledge the use of any source of information besides the course textbook and/or class notes.

Submission Details:

Your submission must be typed and printed (except the comments made by group members on individual solutions, which can be hand-written), as well as preceded by a cover page that includes the names of all group members, their lab sections and the assignment number. The cover page must also include the names of anyone you collaborated with (as much as it is allowed within the course policy) or a line saying that you did not collaborate with anyone else.A submission without a cover page or with missing information on the cover page can lose 5% or more of the total mark. Also a non-typed document can lose another 5% or more of the total mark.

Each individual solution for Part I must include the name of the person who prepared it and the name of the person who read it and provided comments. Your group solution must be clearly marked since that is the solution that will be marked for thoroughness and accuracy. Your mark for Part I is based on your group solution, your individual solution and your comments on the solution of another group member. At least 70% of the mark will be given to the group solution though.

For Part II, only one group solution must be submitted. In cases where multiple solutions are submitted for Part II, or a group solution for Part I is not clearly marked, we reserve the right to pick any of the submitted solutions and only mark that solution.

Assignments should be submitted in hard copies at the designated drop box located on the first floor of CSC building, across from the room 1-45.Drop your assignment in the box designated for this course;otherwise we will not be able to retrieve it. See the course outline for the late submission policy.
