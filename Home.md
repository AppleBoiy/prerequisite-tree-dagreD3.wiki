# Prerequisite Tree

![tree](https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/img/tree_view_screenshot.png)


> This is the wiki page for the Prerequisite Tree repository. The Prerequisite Tree is a tool that converts a spreadsheet containing course data into a graphical representation of the course prerequisites. It utilizes the [dagreD3] library, [D3.js], and [SheetJS] to generate the tree view.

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
<a id="usage"/>

### Usage


1. Open the `tree.js` file in a text editor.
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

[dagreD3]: https://github.com/dagrejs/dagre-d3
[D3.js]: https://d3js.org
[SheetJS]: https://sheetjs.com
[Node.js]: https://nodejs.org/en

[tree.js]: https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/js/tree.js

[Google Sheets]: https://docs.google.com/spreadsheets
