#  README: Python List Operations

##  Description

This Python script demonstrates how to work with lists by performing several common operations. It's a simple example for beginners learning how to manipulate lists in Python.

---

##  What the Script Does

1. **Creates an empty list** named `my_list`.
2. **Appends** the numbers `10`, `20`, `30`, and `40` to the list.
3. **Inserts** the number `15` at the second position (index 1).
4. **Extends** the list with `[50, 60, 70]`.
5. **Removes** the last element from the list.
6. **Sorts** the list in ascending order.
7. **Finds and prints** the index of the value `30`.

---

##  Example Code

```python
# Step 1: Create an empty list
my_list = []

# Step 2: Append elements
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)

# Step 3: Insert 15 at index 1
my_list.insert(1, 15)

# Step 4: Extend the list
my_list.extend([50, 60, 70])

# Step 5: Remove the last item
my_list.pop()

# Step 6: Sort the list
my_list.sort()

# Step 7: Find and print the index of 30
index_of_30 = my_list.index(30)
print("Index of 30:", index_of_30)
```

---

##  Output

```
Index of 30: 3
```

---

##  Requirements

* Python 3.x installed on your system
* Any text editor or Python IDE (e.g., VS Code, PyCharm, IDLE)

---

##  Learning Objective

This script helps you understand:

* Basic list operations: `append()`, `insert()`, `extend()`, `pop()`, `sort()`, `index()`
* How list indexing works in Python
* Practical manipulation of list data

---