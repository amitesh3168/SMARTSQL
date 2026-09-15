# 🤖 Smart SQL — AI-Powered SQL Query Generator

> **Convert natural language into SQL, execute it intelligently, and automatically correct errors using AI.**

**Smart SQL** is an AI-powered SQL query generator and error-correction system designed to simplify database querying for both technical and non-technical users.

Instead of manually writing complex SQL queries, users can simply describe what they want in **natural language**. Smart SQL understands the database schema, generates the appropriate SQL query using an AI model, executes it against PostgreSQL, detects execution errors, and automatically generates a corrected query when required.

The system is designed with **enterprise databases, complex schemas, large datasets, and smaller AI models** in mind.

---

## ✨ Key Features

### 🗣️ Natural Language → SQL

Convert plain-English questions into executable SQL queries using AI.

**Example:**

```text
Input:
Show me all premium customers from New York.

Generated SQL:
SELECT *
FROM customerInfo
WHERE membership = 'Premium'
AND city = 'New York';
```

### 🔧 Automatic SQL Error Correction

If the generated SQL query fails during execution, Smart SQL:

1. Captures the database error.
2. Sends the error and query context to the AI model.
3. Generates a corrected SQL query.
4. Executes the corrected query again.

This creates an automated **Generate → Execute → Correct → Retry** loop.

### 🧠 Schema Awareness

The system extracts the PostgreSQL database schema and provides relevant schema information to the AI model.

This helps the model understand:

* Tables
* Columns
* Data types
* Relationships
* Primary keys
* Foreign keys

### ⚡ Optimized for 7B AI Models

The project is designed to work efficiently with smaller AI models by optimizing schema information and prompts to remain within token limits.

This makes the system more cost-efficient while maintaining practical SQL generation performance.

### 📊 Structured Output

Query execution results are formatted into a structured JSON output containing:

* Natural language query
* Generated SQL
* Corrected SQL
* Execution status
* Query results
* Errors
* Timestamp

---

# 🏗️ System Architecture

```text
                         ┌─────────────────────┐
                         │        User         │
                         │ Natural Language    │
                         │       Query         │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │  AIQueryAssistant   │
                         │   Main Controller   │
                         └──────────┬──────────┘
                                    │
                         ┌──────────▼──────────┐
                         │  DatabaseManager    │
                         │                     │
                         │ Schema Extraction   │
                         │ Query Execution     │
                         └──────────┬──────────┘
                                    │
                              Database Schema
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │    SQLGenerator     │
                         │    AI Powered       │
                         │                     │
                         │ Natural Language    │
                         │       → SQL         │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Query Executor    │
                         │                     │
                         │ Validate & Execute  │
                         └──────────┬──────────┘
                                    │
                         ┌──────────▼──────────┐
                         │    Error Occurred?  │
                         └───────┬───────┬─────┘
                                 │       │
                                NO      YES
                                 │       │
                                 │       ▼
                                 │ ┌─────────────────────┐
                                 │ │   ErrorCorrector    │
                                 │ │      AI Powered      │
                                 │ │                     │
                                 │ │ Error → Correct SQL │
                                 │ └──────────┬──────────┘
                                 │            │
                                 │            ▼
                                 │     Execute Again
                                 │            │
                                 └──────┬─────┘
                                        ▼
                              ┌─────────────────────┐
                              │  Output Formatter   │
                              │    JSON / Table     │
                              └──────────┬──────────┘
                                         │
                                         ▼
                                      User
```

---

# 🔄 Workflow

Smart SQL follows the following pipeline:

```text
Natural Language Input
          │
          ▼
    Schema Extraction
          │
          ▼
     SQL Generation
          │
          ▼
    Query Execution
          │
          ▼
     ┌────────────┐
     │ Successful?│
     └─────┬──────┘
       Yes │ No
           │
           ▼
      Error Corrector
           │
           ▼
      Corrected SQL
           │
           ▼
     Query Execution
           │
           ▼
      Result Formatting
           │
           ▼
       JSON Output
```

### Step-by-Step

**1. User Input**

The user provides a query in natural language.

```text
Find all premium customers from New York.
```

**2. Schema Extraction**

The system retrieves the PostgreSQL database schema and prepares a token-efficient representation for the AI model.

**3. SQL Generation**

The AI model receives:

* User query
* Database schema
* Relevant instructions

and generates the corresponding SQL query.

**4. Query Execution**

The generated SQL is executed against PostgreSQL.

**5. Error Detection**

If execution fails, the database error is captured.

**6. Error Correction**

The error, generated SQL, and schema context are provided to the AI model to generate a corrected SQL query.

**7. Retry**

The corrected SQL query is executed again.

**8. Output**

The final result is formatted and stored in `output.json`.

---

# 🧩 Low-Level Design

## Component Overview

```text
┌──────────────────────┐
│   AIQueryAssistant   │
│                      │
│ Main Controller      │
└──────────┬───────────┘
           │
     ┌─────┼──────┬──────────────┐
     │     │      │              │
     ▼     ▼      ▼              ▼
 Database SQL    Error       Output
 Manager Generator Corrector  Formatter
     │     │      │
     ▼     ▼      ▼
 PostgreSQL  Groq API
```

---

# 📦 Core Components

## `AIQueryAssistant`

Acts as the main controller of the application.

Responsibilities:

* Manage the complete query-processing pipeline
* Coordinate schema extraction
* Generate SQL
* Execute queries
* Handle errors
* Trigger SQL correction
* Return final results

### Main Methods

```text
execute_query()
process_request()
```

---

## `DatabaseManager`

Responsible for communication with PostgreSQL.

Responsibilities:

* Establish database connection
* Extract database schema
* Execute SQL queries
* Return query results
* Capture database errors

### Main Methods

```text
get_schema()
execute_query()
```

---

## `SQLGenerator`

Responsible for converting natural language into SQL using the AI model.

Responsibilities:

* Process user requirements
* Use database schema as context
* Generate SQL
* Optimize prompts for smaller models

### Main Method

```text
generate_sql()
```

---

## `ErrorCorrector`

Responsible for automatically fixing failed SQL queries.

Responsibilities:

* Analyze SQL errors
* Understand database feedback
* Generate corrected SQL
* Preserve the original user intent

### Main Method

```text
correct_sql()
```

---

# 📐 Class Diagram

```text
┌──────────────────────────────┐
│       AIQueryAssistant       │
├──────────────────────────────┤
│ - db: DatabaseManager        │
│ - generator: SQLGenerator    │
│ - corrector: ErrorCorrector  │
│ - schema: str                │
├──────────────────────────────┤
│ + execute_query()            │
│ + process_request()          │
└──────────────┬───────────────┘
               │
      ┌────────┼─────────┐
      │        │         │
      ▼        ▼         ▼
┌──────────┐ ┌──────────┐ ┌──────────────┐
│ Database │ │   SQL    │ │    Error     │
│ Manager  │ │Generator │ │   Corrector  │
├──────────┤ ├──────────┤ ├──────────────┤
│- conn    │ │- client  │ │- client      │
├──────────┤ ├──────────┤ ├──────────────┤
│+ get_    │ │+ generate│ │+ correct_sql │
│  schema()│ │  _sql()  │ │              │
│+ execute │ │          │ │              │
│  _query()│ │          │ │              │
└──────────┘ └──────────┘ └──────────────┘
```

---

# 🔁 Sequence Diagram

```text
User
 │
 │ Natural Language Query
 ▼
AIQueryAssistant
 │
 │ Fetch Schema
 ▼
DatabaseManager
 │
 │ Schema
 ▼
AIQueryAssistant
 │
 │ Generate SQL
 ▼
SQLGenerator
 │
 │ SQL Query
 ▼
AIQueryAssistant
 │
 │ Execute Query
 ▼
DatabaseManager
 │
 ├─────────────── Results ───────────────► AIQueryAssistant
 │
 └─────────────── Error ─────────────────► AIQueryAssistant
                                              │
                                              │ Correct SQL
                                              ▼
                                       ErrorCorrector
                                              │
                                              │ Corrected SQL
                                              ▼
                                       DatabaseManager
                                              │
                                              │ Results
                                              ▼
                                       AIQueryAssistant
                                              │
                                              ▼
                                       Output Formatter
                                              │
                                              ▼
                                             User
```

---

# 🛠️ Tech Stack

| Technology        | Purpose                                |
| ----------------- | -------------------------------------- |
| **Python**        | Core programming language              |
| **PostgreSQL**    | Database                               |
| **Groq API**      | AI-powered SQL generation & correction |
| **psycopg2**      | PostgreSQL database connectivity       |
| **python-dotenv** | Environment variable management        |
| **tabulate**      | Tabular result formatting              |
| **JSON**          | Structured output serialization        |

---

# 📁 Project Structure

```text
Smart-SQL/
│
├── app.py
├── requirements.txt
├── hackathon_database_iitd.sql
├── output.json
├── .env
├── .gitignore
│
├── database/
│   └── database_manager.py
│
├── generator/
│   └── sql_generator.py
│
├── corrector/
│   └── error_corrector.py
│
└── README.md
```

> **Note:** Update the structure above if your repository uses different filenames or folders.

---

# ⚙️ Installation & Setup

## 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Smart-SQL
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
DB_HOST=localhost
DB_NAME=hackathon_iitd
DB_USER=your_username
DB_PASSWORD=your_password
GROQ_API_KEY=your_groq_api_key
```

### ⚠️ Important

Never commit your `.env` file or API keys to GitHub.

Add the following to `.gitignore`:

```gitignore
.env
__pycache__/
*.pyc
```

---

# 🗄️ Database Setup

Make sure PostgreSQL is installed and running.

Create/import the database using:

```bash
psql -d hackathon_iitd -f hackathon_database_iitd.sql
```

Verify that the database is accessible using the credentials configured in `.env`.

---

# ▶️ Running the Application

Run:

```bash
python app.py
```

After execution, the generated results will be stored in:

```text
output.json
```

---

# 📄 Sample Output

```json
[
  {
    "test_case": "Premium Customers in NY",
    "timestamp": "2024-01-20T15:30:45.123456",
    "nl_query": "Show me all premium customers from New York...",
    "generated_sql": "SELECT * FROM customerInfo WHERE membership = 'Premium' AND city = 'New York';",
    "corrected_sql": null,
    "execution_success": true,
    "results": [
      [
        "John",
        "Doe",
        "john.doe@email.com"
      ]
    ],
    "error": null
  }
]
```

### When an Error Occurs

The output can also capture the correction process:

```json
{
  "generated_sql": "SELECT name FROM customerInfo WHERE city = 'New Yrok';",
  "corrected_sql": "SELECT name FROM customerInfo WHERE city = 'New York';",
  "execution_success": true,
  "error": null
}
```

---

# 📊 Evaluation Metrics

Smart SQL can be evaluated using the following metrics:

### 1. SQL Accuracy

Measures whether the generated SQL correctly represents the user's natural-language request.

```text
SQL Accuracy =
Correct SQL Queries / Total Queries
```

### 2. Output Accuracy

Measures whether the executed SQL produces the expected result.

### 3. Execution Success Rate

Measures the percentage of generated queries that execute successfully.

```text
Execution Success Rate =
Successfully Executed Queries / Total Queries × 100
```

### 4. Token Efficiency

Measures how efficiently the AI model uses available tokens while processing database schemas and generating SQL.

This is particularly important for smaller models such as 7B parameter models.

### 5. Time Efficiency

Measures the total time required for:

```text
Schema Processing
      +
SQL Generation
      +
Query Execution
      +
Error Correction
```

---

# 💡 Why Smart SQL?

Traditional SQL querying requires users to understand:

* SQL syntax
* Database structure
* Table relationships
* Joins
* Filtering
* Aggregations
* Database-specific syntax

Smart SQL removes much of this complexity by allowing users to interact with databases using natural language.

```text
Traditional Approach

User → Learn SQL → Understand Schema → Write Query → Debug → Execute


Smart SQL

User → Natural Language → AI → SQL → Execute → Result
                              ↓
                         Error Correction
```

---

# 🚀 Future Enhancements

The project can be extended with:

* 🔹 Support for **MySQL**
* 🔹 Support for **Microsoft SQL Server**
* 🔹 Advanced SQL query optimization
* 🔹 Query performance analysis
* 🔹 Automatic query explanation
* 🔹 Conversational database interaction
* 🔹 Role-based database access
* 🔹 Query history and analytics
* 🔹 BI tool integration
* 🔹 Web-based user interface
* 🔹 Visualization of query results
* 🔹 Multi-database support
* 🔹 Improved schema selection using RAG
* 🔹 Support for larger and more capable AI models

---

# 🔐 Security Considerations

For production deployment, the following security measures should be implemented:

* Store credentials in environment variables or a secure secrets manager.
* Never expose database passwords or API keys.
* Use read-only database users where possible.
* Validate generated SQL before execution.
* Restrict dangerous operations such as `DROP`, `DELETE`, and `TRUNCATE`.
* Implement query timeouts.
* Apply row and resource limits.
* Add authentication and authorization for users.

---

# 🎯 Project Goal

The ultimate goal of Smart SQL is to make database interaction as simple as asking a question.

```text
"Show me the top 10 customers by total purchase amount."

                    ↓

             🤖 Smart SQL

                    ↓

        SQL Generation + Validation
                    ↓
             Error Correction
                    ↓
             Database Execution
                    ↓

             📊 Query Results
```

**No SQL expertise required.**

---

# 👨‍💻 Use Cases

Smart SQL can be useful for:

* 🏢 Enterprise database querying
* 📊 Business analytics
* 👨‍💼 Non-technical business users
* 🧑‍💻 Developers
* 🎓 Students learning SQL
* 📈 Data analysis
* 🔎 Internal data exploration
* 🤖 AI-powered database assistants

---

# ⭐ Conclusion

**Smart SQL** combines **Natural Language Processing, Generative AI, PostgreSQL, and automated error correction** to create an intelligent database querying system.

The system does more than simply generate SQL—it **understands the database schema, executes generated queries, detects failures, corrects SQL errors, and retries automatically**.


