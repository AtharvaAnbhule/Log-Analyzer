# Log Analyzer 



## Overview: Analyze Logs with Ease

**Log Analyzer ** is a powerful Python-based toolkit designed to streamline the way you interact with log files. Whether you're debugging complex applications, monitoring test runs, or simply trying to make sense of verbose log outputs, this tool provides both a Command-Line Interface (CLI) and a Model-Context-Protocol (MCP) server to help you find the insights you need, quickly and efficiently.

**Why use Log Analyzer MCP?**

- **Simplify Log Analysis:** Cut through the noise with flexible parsing, advanced filtering (time-based, content, positional), and configurable context display.
- **Integrate with Your Workflow:** Use it as a standalone `loganalyzer` CLI tool for scripting and direct analysis, or integrate the MCP server with compatible clients like Cursor for an AI-assisted experience.
- **Extensible and Configurable:** Define custom log sources, patterns, and search scopes to tailor the analysis to your specific needs.

## Key Features

- **Core Log Analysis Engine:** Robust backend for parsing and searching various log formats.
- **`loganalyzer` CLI:** Intuitive command-line tool for direct log interaction.
- **MCP Server:** Exposes log analysis capabilities to MCP clients, enabling features like:
  - Test log summarization (`analyze_tests`).
  - Execution of test runs with varying verbosity.
  - Targeted unit test execution (`run_unit_test`).
  - On-demand code coverage report generation (`create_coverage_report`).
  - Advanced log searching: all records, time-based, first/last N records.
- **Hatch Integration:** For easy development, testing, and dependency management.

## Installation 

### From Local Build (For Developers or Testing)

If you have cloned the repository and want to use your local changes:

1. **Ensure Hatch is installed.** (See [Developer Guide](./docs/developer_guide.md#development-environment))
2. **Build the package:**

    ```bash
    hatch build
    ```

    This creates wheel and sdist packages in the `dist/` directory.
3. **Install the local build into your Hatch environment (or any other virtual environment):**
    Replace `<version>` with the actual version from the generated wheel file (e.g., `0.2.7`).

    ```bash
    # If using Hatch environment:
    hatch run pip uninstall log-analyzer-mcp -y && hatch run pip install dist/log_analyzer_mcp-<version>-py3-none-any.whl

    # For other virtual environments:
    # pip uninstall log-analyzer-mcp -y # (If previously installed)
    # pip install dist/log_analyzer_mcp-<version>-py3-none-any.whl
    ```

  

## Getting Started: Using Log Analyzer

There are two primary ways to use Log Analyzer:

1. **As a Command-Line Tool (`loganalyzer`):**
    - Ideal for direct analysis, scripting, or quick checks.
    - Requires Python 3.9+.

2. **As an MCP Server (e.g., with Cursor):**
    - Integrates log analysis capabilities directly into your AI-assisted development environment.
    - For installation, see the [Installation](#installation) section. The MCP server component is included when you install the package.
  

## Configuring and Running the MCP Server

### Configuration

Configuration of the Log Analyzer MCP (for both CLI and Server) is primarily handled via environment variables or a `.env` file in your project root.

- **Environment Variables:** Set variables like `LOG_DIRECTORIES`, `LOG_PATTERNS_ERROR`, `LOG_CONTEXT_LINES_BEFORE`, `LOG_CONTEXT_LINES_AFTER`, etc., in the environment where the tool or server runs.
- **`.env` File:** Create a `.env` file by copying `.env.template` (this template file needs to be created and added to the repository) and customize the values.

 


 **Running the Server Directly (for development/testing):**
    You can run the server directly using its entry point if needed. The `log-analyzer-mcp` command (available after installation) can be used:

    ```bash
    log-analyzer-mcp --transport http --port 8080
    # or for stdio transport
    # log-analyzer-mcp --transport stdio
    ```


