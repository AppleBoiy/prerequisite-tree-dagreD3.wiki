# Prerequisite Tree

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=AppleBoiy_prerequisite-tree&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=AppleBoiy_prerequisite-tree) [![Qodana](https://github.com/AppleBoiy/prerequisite-tree/actions/workflows/code_quality.yml/badge.svg)](https://github.com/AppleBoiy/prerequisite-tree/actions/workflows/code_quality.yml)

This is the wiki page for the Prerequisite Tree repository. The Prerequisite Tree is a tool that converts a spreadsheet containing course data into a graphical representation of the course prerequisites. It utilizes the [dagreD3] library, [D3.js], and [SheetJS] to generate the tree view.


## Table of Contents

- [Overview](#overview)
- [Usage](#usage)
- [Customization](#customization)
- [Contributing](#contributing)
- [Discussions](#discussions)
- [Code of Conduct](#code-of-conduct)
- [Security Policy](#security-policy)
- [License](#license)


## Overview

The Prerequisite Tree tool allows users to visualize and explore the prerequisite relationships between different courses. It fetches course data from a Google Spreadsheet, converts it into a JSON format, and generates a tree view using the [dagreD3] library. Users can hover over nodes to view prerequisite details and navigate the tree to understand the course dependencies.

## Usage

To use the Prerequisite Tree tool, follow these steps:

1. Clone the repository to your local machine.
2. Open the `index.html` file in a web browser.
3. Provide the URL of the spreadsheet in the `spreadsheetUrl` variable inside the `main` function in the `tree.js` file.
4. Save the changes.
5. Run a local server to serve the files. You can use a simple HTTP server like Python's `http.server` module.
6. Open the web browser and navigate to the appropriate address based on your server configuration.
7. The prerequisite tree will be displayed based on the data from the spreadsheet.

## Customization

The Prerequisite Tree tool can be customized to fit your specific needs. Here are some options:

* You can modify the styles in the `tree.css` file to customize the appearance of the prerequisite tree.
* Additional configuration options and functionality can be implemented by modifying the `tree.js` file.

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