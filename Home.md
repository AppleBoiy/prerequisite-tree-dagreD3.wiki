# Prerequisite Tree

![tree](https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/img/tree_view_screenshot.png)


> This is the wiki page for the Prerequisite Tree repository. The Prerequisite Tree is a tool that converts a spreadsheet containing course data into a graphical representation of the course prerequisites. It utilizes the [dagreD3] library, [D3.js], and [SheetJS] to generate the tree view.

# Overview

The Prerequisite Tree tool allows users to visualize and explore the prerequisite relationships between different courses. It fetches course data from a [Google Sheets], converts it into a JSON format, and generates a tree view using the [dagreD3] library. Users can hover over nodes to view prerequisite details and navigate the tree to understand the course dependencies.

# Features

- Converts a [Google Sheets] to JSON format
- Generates an interactive prerequisite tree view
- Highlights and provides details of course prerequisites on mouse hover
- Supports customization of node colors and styles


[dagreD3]: https://github.com/dagrejs/dagre-d3
[D3.js]: https://d3js.org
[SheetJS]: https://sheetjs.com
[Node.js]: https://nodejs.org/en

[tree.js]: https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/js/tree.js

[Google Sheets]: https://docs.google.com/spreadsheets
