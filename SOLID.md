# SOLID Principles  
## S -  SIngle responsibility principle (SRP)  
## O - Open Close principle (OCP)  
## L - Liskov Substitution principle (LSP)  
## I -  Interface Segregation Principle (ISP)  
## D - Dependency Inversion Principle (DIP)  

### a) SIngle responsibility principle (SRP)  
- A class should have only one reason to change.
-  A Class should do only on thing.
-  The class may have multiple methods but all will work for 1 functionality.

### b) Open-close Principle:  
- A class should be open for extension but close for modification.
- Suppose we have a class which saved the work process into DB, now we want to save to MongoDB, save to file, now as per principle,
  making changes in the same classs should be avoided. So we make a class top level DBPersistence which is abstract class and we make
  a concrete classes for- save to SQL DB, save to Mongo DB, Save to file all inheriting the ,main abstract class. and then each class will have its
  implementation due to method overriding.

### c) Liskov Substitution principle (LSP)  
- Subclass sould be substituble for there base classes.
Here the Fixed Deposit account may throw exception because it is inhering withdrawable interface and fixed deposit are not supoposed to be untill some
period of time.

  <img width="1072" height="709" alt="image" src="https://github.com/user-attachments/assets/7aca1153-4e41-4349-900e-dbc370430d45" />
  The solution in order to follow Lsikob Substitution is as follow:
  <img width="1072" height="709" alt="image" src="https://github.com/user-attachments/assets/1cf8d5f7-800a-4dfe-832b-b6fdaab31c74" />
  


