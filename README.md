## QUESTION

Question 10: 

Design a student system in Python with:

Address class (street, city, zipCode)
Student class with name, age, Address, and course list
Store age as a protected attribute and control it using @property
Methods: add_course() and display()

Extend it with:

ScholarshipStudent (add scholarshipAmount and override display())

Your implementation should clearly show:

Composition (Student HAS-A Address)
Proper data validation using @property (age must be valid)
Inheritance and overriding (use super() in display)
Understanding of mutable behavior (course list updates persist)






Output ---- Student ---- 
Name: Rahul 
Age: 20 
Address: MG Road, Guwahati - 781001 
Courses: Math, Physics 
 ---- Scholarship Student ---- 
Name: Anita 
Age: 22 
Address: MG Road, Guwahati - 781001 
Courses: Biology 
Scholarship Amount: ₹50000