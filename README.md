# Exploring LangChain Output Parsers

## Overview

This project demonstrates how to use **LangChain Output Parsers** to convert Large Language Model (LLM) responses into structured and well-organized formats.

Using a Groq-hosted LLM, this notebook explores three important output parsers: `JsonOutputParser`, `StructuredOutputParser`, and `PydanticOutputParser`.

Each parser is implemented with practical examples to understand how LLM responses can be structured, formatted, and validated.

## Objectives

- Understand the purpose of LangChain Output Parsers.
- Generate JSON-formatted responses using `JsonOutputParser`.
- Define response schemas using `StructuredOutputParser`.
- Create structured data models using Pydantic.
- Apply validation rules using `PydanticOutputParser`.
- Build LangChain chains by combining prompts, LLMs, and output parsers.

## Technologies Used

- Python
- LangChain
- LangChain Core
- LangChain Groq
- Pydantic
- Groq LLM

## Output Parsers Covered

### 1. JsonOutputParser

Converts LLM-generated responses into JSON-compatible Python objects.

**Example:** Generate five important points about a given topic and return them in JSON format.

### 2. StructuredOutputParser

Uses predefined response schemas to generate structured information.

**Example:** Generate country details such as capital city, continent, currency, population, GDP, languages, and area.

### 3. PydanticOutputParser

Uses Pydantic models to define the expected output structure and validate generated responses.

**Example:** Generate structured information about a person using fields such as name, age, gender, city, and food, with validation rules.

## Project Workflow

1. Install the required libraries.
2. Import the necessary packages.
3. Configure the Groq-hosted LLM.
4. Implement `JsonOutputParser`.
5. Implement `StructuredOutputParser` using response schemas.
6. Define a Pydantic model and implement `PydanticOutputParser`.
7. Create and execute LangChain chains.
8. Examine the structured outputs.

## Installation

Install the required libraries:

```bash
pip install langchain langchain-groq langchain-core langchain-community pydantic
```

## API Configuration

This project uses the Groq API to access the LLM.

Set your API key securely using an environment variable:

```python
import os

os.environ["GROQ_API_KEY"] = "your_api_key"
```

**Note:** Never upload API keys or other credentials to a public GitHub repository.

## How to Run

1. Clone this repository.
2. Install the required dependencies.
3. Configure your Groq API key securely.
4. Open the Jupyter Notebook.
5. Execute the cells sequentially to explore each output parser.

## Learning Outcomes

Through this project, we understand how to:

- Structure unformatted LLM responses.
- Generate JSON-compatible outputs.
- Define custom response schemas.
- Validate structured data using Pydantic.
- Integrate output parsers into LangChain workflows.

## Conclusion

LangChain Output Parsers play an important role in making LLM responses more structured, consistent, and usable.

This notebook provides a practical understanding of three commonly used output parsers and demonstrates how they can be integrated into LLM applications.

---

**Topics:** LangChain | Generative AI | Large Language Models | Output Parsers | JSON | Pydantic | Python

## Author

**Sruthi Aluvala**

B.Tech – Information Technology

**Areas of Interest:** Data Science | Generative AI | Machine Learning | Python
