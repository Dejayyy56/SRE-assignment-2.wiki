# Technical Information 

## Programming Language
- **Python**

## License
- Apache License 2.0

#  System Requirements
- Python 3.7+ 
- Supported Databases: MySQL, PostgreSQL, SQLite

# Key Components
1. **DAGs (Directed Acyclic Graphs)**: Define workflows.
2. **Tasks**: Individual units of work within DAGs.
3. **Scheduler**: Executes tasks as per the defined schedule.
4. **Web UI**: Interface for managing and monitoring workflows.
5. **Plugins**: Extend the functionality of Airflow.

#  Architecture Overview
- **Core**: DAG parser and Executor.
- **Scheduler**: Determines the next tasks to execute.
- **Worker**: Executes the tasks.
- **Web Server**: Hosts the monitoring UI.
- **Metadata Database**: Stores all task and DAG information.
