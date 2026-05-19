# project
# Movie & Series System

## Project Description
This project is a simple Movie and Series Management System created using C++.

The program allows the user to:
- Add movies or series
- Display all saved data
- Search by title
- Exit the program

---

## Programming Concepts Used

### 1. Struct
We used `struct` to store movie information such as:
- Title
- Type
- Year
- Rating

Example:
```cpp
struct Movie
{
    string title;
    string type;
    int year;
    float rating;
};
