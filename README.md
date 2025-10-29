# 📚 Library Management Application

## 📖 Description

This application manages a library, allowing for the addition and tracking of books, readers, librarians, and loans. It also provides search, reporting, and organizational functions, using inheritance where appropriate, organized data collections, and a service class for the main logic.

---

## 📦 List of Objects Used

The application uses the following 8 object types:

- **Author** — represents a writer of the books.
- **Book** — represents a book available in the library.
- **Reader** — represents a person who can borrow books.
- **Librarian** — an employee responsible for managing books and readers.
- **Publisher** — the entity that publishes a book.
- **Section** — the thematic or organizational area for books in the library.
- **Loan** — the record of a book loan made by a reader.
- **Person** — the base class for Reader and Librarian (via inheritance).

---

## 🛠️ List of Available Actions

1.  Add a book to the library
2.  Register a new reader
3.  Register a librarian
4.  Loan a book
5.  Return a book
6.  Display all books available in stock
7.  Display books by a specific author
8.  Display all loans for a specific reader
9.  Find the book with the most available copies
10. Search for a book by title (partial search)
11. Display the top 3 most active readers (by number of loans)
12. Display all books from a specific section, ordered alphabetically

---

## 📂 Data Collections Used

Data is managed in collections:

- `books` (TreeSet with titles sorted alphabetically)
- `author_list`
- `reader_list`
- `librarian_list`
- `publisher_list`
- `section_list`
- `loans` (HashMap with Reader as key, list of loans as value)

---

## 🏛️ Inheritance

The class structure uses inheritance to efficiently manage common information:

- The **Person** class is the base class, containing common data such as name, surname, CNP.
- **Reader** and **Librarian** inherit from the Person class and add specific attributes and methods:
    - Reader additionally has a reader ID and a list of loans.
    - Librarian has an employee code and administrative functions.

---

## 🛎️ Service Class

The `LibraryService` class manages the main application logic:

- Contains methods for each available action in the application.
- Interacts with the data collections to add, search, update, or delete records.
- Performs searches, sorting, rankings, and custom displays based on given criteria.
- Ensures the separation of business logic from the user interface.

---
