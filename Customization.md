## Customization

### Preparing the Spreadsheet

To use the Prerequisite Tree tool, you need to prepare a spreadsheet containing the course data. Follow these steps to
prepare the spreadsheet:

1. Create a new spreadsheet using a program like [Google Sheets].
2. Create a table to represent the course data. The table should have the following columns:

   | code    | abbr    | parent | children | conditions          | year | term | full name (ENG)                  | credit |
   |---------|---------|--------|----------|---------------------|------|------|----------------------------------|--------|
   | 204101  | CS101   |        | 204201   |                     | 1    | 1    | Introduction to Computer Science | 3      |
   | 204201  | CS201   | 204101 | 204301   |                     | 1    | 2    | Data Structures and Algorithms   | 4      |
   | 204301  | CS301   | 204201 |          | Consent of the dept | 2    | 1    | Software Engineering             | 3      |
   | 204401  | CS401   | 204301 |          | Third year standing | 3    | 2    | Advanced Programming             | 4      |
   | 206101  | MATH101 |        |          |                     | 1    | 1    | Introduction to Mathematics      | 3      |
   | 206201  | MATH201 | 206101 |          |                     | 2    | 2    | Calculus                         | 4      |

    - `code`: Represents the course code or identifier.
    - `abbr`: Represents the abbreviation or short form of the course name.
    - `parent`: Represents the parent course code or identifier if there is any.
    - `children`: Represents the child course codes or identifiers if there are any. Use a comma-separated list if there
      are multiple children.
    - `conditions`: Represents any specific conditions or prerequisites for the course.
    - `year`: Represents the academic year in which the course is offered.
    - `term`: Represents the academic term or semester in which the course is offered.
    - `full name (ENG)`: Represents the full name of the course in English.
    - `credit`: Represents the credit value assigned to the course.

3. Fill in the table with the relevant course data, including course codes, names, prerequisites, and descriptions (if
   applicable). Make sure to use the correct course codes for prerequisites to establish the prerequisite relationships
   accurately.
4. Save the spreadsheet and make sure it is accessible online.

Once you have prepared the spreadsheet, you can use it with the Prerequisite Tree tool to generate a graphical
representation of the course prerequisites.

* You can modify the styles in the [tree.css] file to customize the appearance of the prerequisite tree.
* Additional configuration options and functionality can be implemented by modifying the [tree.js] file.
