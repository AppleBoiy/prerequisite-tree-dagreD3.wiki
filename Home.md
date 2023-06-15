# Prerequisite Tree

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=AppleBoiy_prerequisite-tree&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=AppleBoiy_prerequisite-tree) [![Qodana](https://github.com/AppleBoiy/prerequisite-tree/actions/workflows/code_quality.yml/badge.svg)](https://github.com/AppleBoiy/prerequisite-tree/actions/workflows/code_quality.yml)

![tree](https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/img/tree_view_screenshot.png)


This is the wiki page for the Prerequisite Tree repository. The Prerequisite Tree is a tool that converts a spreadsheet containing course data into a graphical representation of the course prerequisites. It utilizes the [dagreD3] library, [D3.js], and [SheetJS] to generate the tree view.


## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Usage](#usage)
- [Customization](#customization)
    - [Preparing the Spreadsheet](#preparing-the-spreadsheet)
- [Contributing](#contributing)
- [Discussions](#discussions)
- [Code of Conduct](#code-of-conduct)
- [Security Policy](#security-policy)
- [License](#license)


## Overview

The Prerequisite Tree tool allows users to visualize and explore the prerequisite relationships between different courses. It fetches course data from a [Google Sheets], converts it into a JSON format, and generates a tree view using the [dagreD3] library. Users can hover over nodes to view prerequisite details and navigate the tree to understand the course dependencies.

## Getting Started

### Prerequisites

Before you can use the Prerequisite Tree tool, ensure that you have the following prerequisites:

- [Node.js](https://nodejs.org/en) (version 12 or higher)
- [Python](https://www.python.org) (version 3 or higher)
- A modern web browser with SVG support

In addition, you will need to have the `http.server` module installed in Python. You can install it by following these steps:

1. Open your command-line interface.
2. Run the following command to install `http.server`:
   ```shell
   pip install http.server
   ```

Please make sure to have Node.js and Python installed on your system, and ensure that your web browser supports SVG rendering.


### Installation

1. Clone the repository:
   ```shell
   git clone https://github.com/AppleBoiy/prerequisite-tree.git
    ```

2. Navigate to the project directory
    ```shell
    cd prerequisite-tree
    ```

3. install the dependencies
    ```shell
    npm install
    ```

### Usage

1. Open the `index.html` file in a web browser.
2. Provide the URL of the spreadsheet in the [spreadsheetUrl](https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/js/tree.js#L6) variable inside the [tree.js] file.
   ```javascript {.line-numbers}
   // Some code above

   const main = () => {
       const spreadsheetUrl = "https://link/to/your/spreadsheets";
       //Rest of the code goes here
   }

   // Some code below
   ```
   Save the changes.

3. Run a local server to serve the files. You can use the following command with Python:
    ```shell
   python -m http.server
    ```
4. Open the web browser and navigate to http://localhost:8000 (or the appropriate address based on your server
   configuration).
5. The prerequisite tree will be displayed based on the data from the spreadsheet.


## Customization

### Preparing the Spreadsheet

To use the Prerequisite Tree tool, you need to prepare a spreadsheet containing the course data. Follow these steps to
prepare the spreadsheet:

1. Create a new spreadsheet using a program like [Microsoft Excel] or [Google Sheets].
2. Create a table to represent the course data. The table should have the following columns:

   | code    | abbr    | parent | children | conditions                | year | term | full name (ENG)                  | credit | 
   |---------|---------|--------|----------|---------------------------|------|------|----------------------------------|--------|
   | 204101  | CS101   |        | 204201   |                           | 2022 | 1    | Introduction to Computer Science | 3      |
   | 204201  | CS201   | 204101 | 204301   |                           | 2022 | 2    | Data Structures and Algorithms   | 4      |
   | 204301  | CS301   | 204201 |          | Consent of the department | 2023 | 1    | Software Engineering             | 3      |
   | 204401  | CS401   | 204301 |          | Third year standing       | 2023 | 2    | Advanced Programming             | 4      |
   | 206101  | MATH101 |        |          |                           | 2022 | 1    | Introduction to Mathematics      | 3      |
   | 206201  | MATH201 | 206101 |          |                           | 2022 | 2    | Calculus                         | 4      |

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


## Contributing

Contributions are welcome! If you have any suggestions, improvements, or bug fixes, please feel free to contribute. You can:

- Open an issue to discuss potential changes or report a bug.
- Fork the repository and submit a pull request with your modifications.

Please make sure to follow the [Contributing Guidelines](https://github.com/AppleBoiy/prerequisite-tree/blob/main/.github/CONTRIBUTING.md) when submitting pull requests.

## Discussions

The Discussions section is a place where you can ask questions, share ideas, and engage in conversations with the community. Feel free to start a new discussion or participate in existing ones. We encourage open and respectful communication.

Visit the [Discussions](https://github.com/AppleBoiy/prerequisite-tree/discussions) page to join the conversation.

## Code of Conduct

We expect all contributors and community members to abide by our Code of Conduct. This ensures a welcoming and inclusive environment for everyone involved in the project. We encourage you to read the full version of our Code of Conduct before participating.

Read the [Code of Conduct](https://github.com/AppleBoiy/prerequisite-tree/blob/main/.github/CODE_OF_CONDUCT.md) to learn more.

## Security Policy

The Security Policy outlines how we handle and respond to security vulnerabilities in the Prerequisite Tree project. If you discover a security issue or have concerns about the project's security, please follow the guidelines mentioned in the Security Policy.

Review the [Security Policy](https://github.com/AppleBoiy/prerequisite-tree/blob/main/.github/SECURITY.md) for more details.


## License

This project is licensed under the [MIT License](https://github.com/AppleBoiy/prerequisite-tree/blob/main/LICENSE).

[dagreD3]: https://github.com/dagrejs/dagre-d3
[D3.js]: https://d3js.org
[SheetJS]: https://sheetjs.com
[Node.js]: https://nodejs.org/en

[tree.js]: https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/js/tree.js

[Google Sheets]: https://docs.google.com/spreadsheets
[Microsoft Excel]: https://www.microsoft.com/en-us/microsoft-365/excel
