The current satay code base contains large scripts (such as transposon-mapping.py) that perform many tasks and some modules that are called in these scripts. In order keep the code base easy to understand and accessible for testing, the code needs to be refactored. Refactoring is the technique of changing an application (either the code or the architecture) so that it behaves the same way on the outside, but internally has improved. These improvements can be stability, performance, or reduction in complexity.

## Modular Code
Modular programming refers to the process of breaking a large, unwieldy programming task into separate, smaller, more manageable subtasks or **modules**. Individual modules can then put combined like building blocks to create a larger application.

There are several advantages to modularizing code in a large application:

- **Simplicity:** Rather than focusing on the entire problem at hand, a module typically focuses on one relatively small portion of the problem. If you’re working on a single module, you’ll have a smaller problem domain to wrap your head around. This makes development easier and less error-prone.

- **Maintainability:** Modules are typically designed so that they enforce logical boundaries between different problem domains. If modules are written in a way that minimizes interdependency, there is decreased likelihood that modifications to a single module will have an impact on other parts of the program. (You may even be able to make changes to a module without having any knowledge of the application outside that module.) This makes it more viable for a team of many programmers to work collaboratively on a large application.

- **Reusability:** Functionality defined in a single module can be easily reused (through an appropriately defined interface) by other parts of the application (or other applications entirely). This eliminates the need to duplicate code.

- **Scoping:** Modules typically define a separate [namespace](https://realpython.com/python-namespaces-scope/), which helps avoid collisions between identifiers in different areas of a program.

From: https://realpython.com/python-modules-packages/

## Code improvements
While you're refactoring the code base to make it more modular, you might find better ways of writing the code altogether. Might as well take the opportunity!

### DRY
**D**on't **R**epeat **Y**ourself.

### Comprehensions
List comprehensions are one of the most iconic Python structures.

```
my_numbers = [1,2,3,4,5]
odd_numbers = []
for item in my_numbers:
  if item % 2 == 1:
    odd_numbers.append(item)
print(odd_numbers) # [1, 3, 5]
```

```
my_numbers = [1,2,3,4,5]
odd_numbers = [item for item in my_numbers if item % 2 == 1]
```


### Resources
- https://realpython.com/python-modules-packages/