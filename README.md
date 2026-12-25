# EUCitizen Class Example

Simple Python example demonstrating **inheritance** and **class variables**.

## Description

This program shows how a child class (`EUCitizen`) can inherit from a parent class (`Person`) and keep a shared counter of how many EUCitizen objects have been created.

### Classes

#### `Person`
Base class that stores basic personal information.

- **Attributes**:
  - `name` (str)
  - `surname` (str)

#### `EUCitizen` (inherits from `Person`)
Represents a European citizen and tracks the total number of instances created.

- **Class variable**:
  - `recordNum` → counts how many `EUCitizen` objects have been created
- **Additional attribute**:
  - `nationality` (str)

## How it works

Every time a new `EUCitizen` object is created, the class variable `recordNum` is increased by 1.

## Example Output

The value of our class variable before creating the first EUCitizen object is 0 The value of our class variable after creating the first EUCitizen object is 1 The value of our class variable after creating the second EUCitizen object is 2


## Code

```python
class Person:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname


class EUCitizen(Person):
    recordNum = 0
    
    def __init__(self, name, surname, nationality):
        super().__init__(name, surname)
self.nationality = nationality
        EUCitizen.recordNum += 1


print("--------------------------------------------")

print("The value of our class variable before creating the first EUCitizen object is  %d" % (EUCitizen.recordNum))

c1 = EUCitizen("katt", "Papa", "spanish")
print("The value of our class variable after creating the first EUCitizen object is  %d" % (EUCitizen.recordNum))

c2 = EUCitizen("katt", "Papa", "spanish")
print("The value of our class variable after creating the second  EUCitizen object is  %d" % (EUCitizen.recordNum))
      Key Concepts Demonstrated

    Inheritance (EUCitizen inherits from Person)
    super() method
    Class variables vs instance variables
    Object creation and state tracking
  
