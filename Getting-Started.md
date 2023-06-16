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
2. Provide the URL of the spreadsheet in the [spreadsheetUrl](https://github.com/AppleBoiy/prerequisite-tree/blob/main/docs/js/tree.js#L6) variable inside the `tree.js` file.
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
