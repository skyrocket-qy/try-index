# Database Index Performance Analyzer

This project is a powerful tool designed to automate the process of finding the optimal database index configuration for your application. It systematically tests different index combinations and measures their impact on performance, providing you with concrete data to make informed decisions.

## Features

-   **Automated Index Testing:** Automatically generates and tests all possible permutations of indexes for a given set of columns.
-   **Performance Measurement:** Uses `k6` load testing to measure the performance of your application's API endpoints with different index configurations.
-   **Data-Driven Decisions:** Generates a `results.csv` file with clear and concise performance metrics, enabling you to choose the best index strategy based on empirical evidence.
-   **Extensible and Configurable:** Easily configure the database connection, table name, and columns to be indexed through a simple YAML configuration file.

## How it Works

The project follows a systematic process to determine the most performant index configuration:

1.  **Configuration Loading:** The main script, `main.py`, starts by loading the database connection details and test parameters from a `.env` YAML file.
2.  **Index Permutation Generation:** It generates all possible permutations of indexes for the columns you specify in the configuration.
3.  **Iterative Testing:** For each generated index permutation, the script performs the following steps:
    a.  **Create Index:** It creates the database index.
    b.  **Load Testing:** It executes a `k6` load test script (`index.js`) that sends requests to your application's API endpoints.
    c.  **Metric Extraction:** It parses the `result.json` output from the `k6` test to extract key performance metrics (e.g., median request duration).
    d.  **Result Logging:** The extracted metrics, along with the corresponding index name, are appended to the `results.csv` file.
    e.  **Drop Index:** It removes the created index to ensure a clean state for the next iteration.
4.  **Analysis:** After the script has tested all index combinations, you can analyze the `results.csv` file to identify the index that provides the best performance for your application.

## Prerequisites

Before you begin, ensure you have the following installed:

-   **Python 3:** The main script is written in Python.
-   **MySQL Connector for Python:** To connect to the MySQL database. You can install it via pip:
    ```bash
    pip install mysql-connector-python
    ```
-   **PyYAML:** To parse the `.env` configuration file. You can install it via pip:
    ```bash
    pip install pyyaml
    ```
-   **k6:** The load testing tool. You can find the installation instructions for your operating system on the [official k6 website](https://k6.io/docs/getting-started/installation/).
-   **A running instance of the application:** The `k6` script sends requests to `http://localhost:8080`. You need to have your application running and accessible at this address.
-   **A MySQL Database:** You need a MySQL database that the script can connect to and that contains the table you want to test.

## Setup

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install Python dependencies:**
    As mentioned in the prerequisites, you need to install `mysql-connector-python` and `pyyaml`. You can do this using pip:
    ```bash
    pip install mysql-connector-python pyyaml
    ```

3.  **Create and configure the `.env` file:**
    Create a file named `.env` in the root of the project directory. This file will contain the configuration for the script. Here is an example of what the file should look like:

    ```yaml
    db:
      host: "localhost"
      user: "your_username"
      password: "your_password"

    table: "your_table_name"
    indexes:
      - "column1"
      - "column2"
      - "column3"
    ```

    -   Replace `"your_username"`, `"your_password"`, and `"your_table_name"` with your actual database credentials and table name.
    -   The `indexes` list should contain the names of the columns you want to test for indexing.

## Usage

Once you have completed the setup, you can run the performance analyzer by executing the `main.py` script:

```bash
python main.py
```

The script will then start the testing process. It will print information to the console as it creates indexes, runs the load tests, and logs the results.

## Results

The script will generate a `results.csv` file in the project's root directory. This file contains the performance metrics for each index combination tested. Here is an example of what the file might look like:

```csv
open_alarm_duration,close_alarm_duration,suspend_alarm_duration,process_alarm_duration,index_name
123.45,234.56,345.67,456.78,idx_column1
111.22,222.33,333.44,444.55,idx_column2
...
```

-   **open_alarm_duration:** The median duration (in milliseconds) of the `/getOpenAlarms` API call.
-   **close_alarm_duration:** The median duration (in milliseconds) of the `/getCloseAlarms` API call.
-   **suspend_alarm_duration:** The median duration (in milliseconds) of the `/getSuspendAlarms` API call.
-   **process_alarm_duration:** The median duration (in milliseconds) of the `/getProcessAlarms` API call.
-   **index_name:** The name of the index that was used for the test.

By analyzing this file, you can compare the performance of different index combinations and choose the one that best suits your needs.
