# PYTHON MODULE---6

### NAME : DEEPAK PRABHAKARAANN VB
### REFERENCE NUMBER : 212225060045
### DATA : 01.06.2026

#  EXPERIMENT-6(A): POLYMORPHISM

## AIM
created two classes Ferrari and BMW. They have the same instance method names fuel_type() and max_speed(). However, we have not linked both the classes nor have we used inheritance. Pack two different objects into a tuple and iterate through it using a car variable. 

Note:It is possible due to polymorphism because we have added the same method in both classes Python first checks the object’s class type and executes the method present in its class.

## ALGORITHM
* **Start**
* **Define Ferrari Class**: Create a class named `Ferrari`.
* **Define Ferrari Methods**: Inside the `Ferrari` class, define two instance methods: `fuel_type()` to return or print the fuel specification, and `max_speed()` to return or print the maximum speed capability.
* **Define BMW Class**: Create an independent class named `BMW` without linking it to the `Ferrari` class or using inheritance.
* **Define BMW Methods**: Inside the `BMW` class, define the identical instance method names: `fuel_type()` and `max_speed()`.
* **Instantiate Objects**: Create one instance object of the `Ferrari` class and one instance object of the `BMW` class.
* **Pack Objects into Tuple**: Combine both created object instances into a single tuple collection.
* **Start Iteration Loop**: Implement a `for` loop that iterates through the tuple, assigning the current object to a loop variable named `car` during each cycle.
* **Invoke Polymorphic Methods**: Inside the loop body, call `car.fuel_type()` and `car.max_speed()` to let Python dynamically execute the appropriate class method based on the current object type.
* **End**

 ## PROGRAM
 ```
class Ferrari:
    def fuel_type(self):
        print("Petrol")

    def max_speed(self):
        print("Max speed 350")

class BMW:
    def fuel_type(self):
        print("Diesel")

    def max_speed(self):
        print("Max speed is 240")

ferrari = Ferrari()
bmw = BMW()

# iterate objects of same type
for car in (ferrari, bmw):
    # call methods without checking class of object
    car.fuel_type()
    car.max_speed()
```

## OUTPUT
<img width="471" height="326" alt="image" src="https://github.com/user-attachments/assets/012f00a9-8902-4ad1-8881-1054831e12f6" />

## RESULT
Thus the python program for the given question has been executed successfully.


# EXPERIMENT-6(B): OPERATOR OVERLOADING 

## AIM
Write a Python program for simply using the overloading operator for adding two objects.

## ALGORITHM
* **Start**
* **Define Class**: Create a class (e.g., named `Distance` or `Number`) to represent the custom objects.
* **Define Constructor**: Inside the class, define the `__init__` method to initialize an instance attribute with a numeric value.
* **Overload Addition Operator**: Define the special magic method `__add__` which accepts `self` and `other` as parameters.
* **Compute Combined Sum**: Inside the `__add__` method, add the attribute of `self` to the attribute of `other`.
* **Return New Instance**: Create and return a new instance of the class initialized with the calculated combined sum.
* **Instantiate First Object**: Create the first object instance by passing an initial numeric value to the class constructor.
* **Instantiate Second Object**: Create the second object instance by passing another numeric value to the class constructor.
* **Perform Object Addition**: Add the two object instances together using the standard `+` operator, which implicitly triggers the custom `__add__` method.
* **Display Result**: Print the attribute value of the resulting object to verify that the addition operation was successful.
* **End**

## PROGRAM
```
class col:
    def __init__(self,a,b):
        self.a=a
        self.b=b
    def __add__(self,o):
        
        print(f"adding integers : {self.a+self.b}")
        print(f"adding strings : {o.a+o.b}")
a1=int(input())
s1=int(input())
a2=input()
s2=input()
ob1=col(a1,s1) 
ob2=col(a2,s2)
ob1+ob2
```

## OUTPUT
<img width="667" height="417" alt="image" src="https://github.com/user-attachments/assets/5ad5a8f9-a55c-4209-bdec-f0c7bf71a72f" />

## RESULT
Thus the python program for the given question has been executed successfully.


# EXPERIMENT-6(C): ENCAPSULATION

## AIM
Create a Class  Student with the private members name and age ,Add getter and setter to initialize the age variable.

## ALGORITHM
* **Start**
* **Define Class**: Create a class named `Student`.
* **Define Constructor**: Inside the class, define the `__init__` constructor method that accepts `name` and `age` as parameters.
* **Initialize Private Attributes**: Prefix the instance variables with a double underscore (`self.__name` and `self.__age`) to declare them as private members.
* **Define Getter Method**: Create a method named `get_age` that returns the value of the private attribute `self.__age`.
* **Define Setter Method**: Create a method named `set_age` that accepts a new value as a parameter and assigns it to the private attribute `self.__age`.
* **Instantiate Object**: Create an instance object of the `Student` class by passing an initial name and age to the constructor.
* **Modify Private Attribute**: Invoke the `set_age` setter method with a new age value to update the private variable.
* **Access Private Attribute**: Invoke the `get_age` getter method to retrieve the updated age.
* **Print Result**: Display the retrieved age value to confirm successful initialization and encapsulation.
* **End**

## PROGRAM
```
class Student:
    def __init__(self, name, age):
        # private member
        self.name = name
        self.__age = age

    # getter method
    def get_age(self):
        return self.__age

    # setter method
    def setage(self,a):
        self.__age=a
    

stud = Student('Jessa', 14)

# retrieving age using getter
print('Name:', stud.name, stud.get_age())

# changing age using setter
stud.setage(16)
# retrieving age using getter
print('Name:', stud.name, stud.get_age())
```

## OUTPUT
<img width="435" height="267" alt="image" src="https://github.com/user-attachments/assets/54327c9d-36eb-4943-992a-4c3bb4ce8664" />

## RESULT
Thus the python program for the given question has been executed successfully.


# EXPERIMENT-6(D): ABSTRACTION

## AIM
Create  Absclass is the abstract class that inherits from the ABC class from the abc module. It contains an abstract method task() and a print() method which are visible by the user. Two other classes inheriting from this abstract class are test_class and example_class. Both of them have their own task() method (extension of the abstract method).

After the user creates objects from both the test_class and example_class classes and invoke the task() method for both of them, the hidden definitions for task() methods inside both the classes come into play.

## ALGORITHM
* **Start**
* **Import Abstract Module**: Import the `ABC` class and the `abstractmethod` decorator from the built-in `abc` module.
* **Define Abstract Base Class**: Create an abstract class named `Absclass` that inherits from `ABC`.
* **Define Abstract Method**: Inside `Absclass`, define a method named `task()` and decorate it with `@abstractmethod` to leave its implementation empty.
* **Define Concrete Method**: Inside `Absclass`, define a standard instance method named `print()` that contains a visible message or action available to all subclasses.
* **Define First Concrete Subclass**: Create a class named `test_class` that inherits from `Absclass`.
* **Implement First Task Extension**: Inside `test_class`, override the `task()` method to define its own specific hidden implementation.
* **Define Second Concrete Subclass**: Create a class named `example_class` that inherits from `Absclass`.
* **Implement Second Task Extension**: Inside `example_class`, override the `task()` method to define its own unique hidden implementation.
* **Instantiate Subclass Objects**: Create one instance object of `test_class` and another instance object of `example_class`.
* **Invoke First Implementation**: Call the `task()` method using the `test_class` object to execute its specific overridden definition.
* **Invoke Second Implementation**: Call the `task()` method using the `example_class` object to execute its specific overridden definition.
* **End**

## PROGRAM
```
from abc import ABC, abstractmethod
class Absclass(ABC):
    def print(self,x):
        print("Passed value: ", x)
    @abstractmethod
    def task(self):
        print("We are inside Absclass task")
 
class test_class(Absclass):
    def task(self):
        print("We are inside test_class task")
        
 
class example_class(Absclass):
    def task(self):
        print("We are inside example_class task")
 
#object of test_class created
test_obj=test_class()
test_obj.task()
test_obj.print(100)
#object of example_class created
example_obj=example_class()
example_obj.task()
example_obj.print(200)
print("test_obj is instance of Absclass? ", isinstance(test_obj, Absclass))

print("example_obj is instance of Absclass? ", isinstance(example_obj, Absclass))
```

## OUTPUT
<img width="1065" height="354" alt="image" src="https://github.com/user-attachments/assets/18e48671-e5c0-4d37-9ec4-7ca343c83cc3" />

## RESULT
Thus the python program for the given question has been executed successfully.


# EXPERIMENT-6(E): ABSTRACTION

## AIM
Create an abstract class Payment with an abstract methos payment .create two subclasses creditcardpayment and mobilewalletpayment,
which can implement the abstract method.invoke the method using the objects of the abstract class.

## ALGORITHM
* **Start**
* **Import Abstract Module**: Import the `ABC` class and the `abstractmethod` decorator from the built-in `abc` module.
* **Define Abstract Base Class**: Create an abstract class named `Payment` that inherits from `ABC`.
* **Define Abstract Method**: Inside the `Payment` class, define a method named `payment()` and mark it with the `@abstractmethod` decorator to leave it empty of implementation details.
* **Define First Subclass**: Create a class named `creditcardpayment` that inherits from the `Payment` abstract class.
* **Implement First Payment Method**: Inside `creditcardpayment`, override and implement the specific transaction logic for the `payment()` method.
* **Define Second Subclass**: Create a class named `mobilewalletpayment` that inherits from the `Payment` abstract class.
* **Implement Second Payment Method**: Inside `mobilewalletpayment`, override and implement the specific transaction logic for the `payment()` method.
* **Instantiate Subclass Objects**: Create one instance object from the `creditcardpayment` class and another instance object from the `mobilewalletpayment` class.
* **Invoke Overridden Methods**: Execute the `payment()` method on both instantiated objects to demonstrate abstract class method resolution.
* **End**

## PROGRAM
```
from abc import ABC, abstractmethod
class Payment(ABC):
    def print_slip(self, amount):
        print('Purchase of amount- ', amount)
    @abstractmethod
    def payment(self,a):
        pass
class CreditCardPayment(Payment):
    def payment(self,a):
        print(f"Credit card payment of-  {a}")
class MobileWalletPayment(Payment):
    def payment(self,a):
        print(f"Mobile wallet payment of-  {a}")
obj = CreditCardPayment()
obj.payment(100)
obj.print_slip(100)
print(isinstance(obj, Payment))
obj = MobileWalletPayment()
obj.payment(200)
obj.print_slip(200)
print(isinstance(obj, Payment))
```

## OUTPUT
<img width="729" height="359" alt="image" src="https://github.com/user-attachments/assets/c21b17a7-ce33-40b1-8a45-5290295365d9" />

## RESULT
Thus the python program for the given question has been executed successfully.
