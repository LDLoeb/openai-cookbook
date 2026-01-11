# Python APIs and LangChain Tutorial

A guide for programmers coming from BASIC, FORTRAN, and Pascal

## Table of Contents

1. [Understanding APIs](#understanding-apis)
2. [Making HTTP Requests](#making-http-requests)
3. [Working with JSON Data](#working-with-json-data)
4. [API Authentication](#api-authentication)
5. [Introduction to LangChain](#introduction-to-langchain)
6. [Practical Examples](#practical-examples)
7. [Best Practices](#best-practices)

---

## Understanding APIs

### What is an API?

**API (Application Programming Interface)** is a way for programs to communicate with each other over the internet or locally.

**Classic Programming Analogy:**
- In FORTRAN/Pascal, you might read data from a file on disk
- With APIs, you "read data" from a server somewhere on the internet
- Instead of `OPEN(UNIT=10, FILE='DATA.TXT')`, you make a request to a URL

### Types of APIs

**REST APIs** (most common):
- Use HTTP requests (like web browsers use)
- Send data as JSON (JavaScript Object Notation)
- Think of it like: you send a letter (request), get a response back

**Key Concepts:**
```
Classic File I/O          →  Modern API Call
-----------------            ---------------
OPEN file                 →  Connect to URL
READ data                 →  GET request
WRITE data                →  POST request
CLOSE file                →  Connection closes automatically
```

---

## Making HTTP Requests

### The `requests` Library

Python's `requests` library makes API calls simple.

**Installation:**
```bash
pip install requests
```

### Basic GET Request

**Comparison to Classic File Reading:**

```python
# FORTRAN-style file reading (conceptual)
# OPEN(10, FILE='weather.dat')
# READ(10, *) temperature

# Python API call - similar concept!
import requests

response = requests.get('https://api.weather.com/current')
data = response.json()
temperature = data['temp']
```

### Complete GET Example

```python
import requests

# Make a request to get data
url = 'https://api.github.com/users/python'
response = requests.get(url)

# Check if successful (like checking file OPEN status)
if response.status_code == 200:
    data = response.json()  # Parse the response
    print(f"Name: {data['name']}")
    print(f"Public repos: {data['public_repos']}")
else:
    print(f"Error: {response.status_code}")
```

### HTTP Methods (Like File Operations)

```python
# GET - Retrieve data (like READ)
response = requests.get('https://api.example.com/users')

# POST - Send new data (like WRITE to create)
new_user = {'name': 'John', 'age': 30}
response = requests.post('https://api.example.com/users', json=new_user)

# PUT - Update existing data (like WRITE to update)
updated_user = {'name': 'John', 'age': 31}
response = requests.put('https://api.example.com/users/123', json=updated_user)

# DELETE - Remove data (like DELETE file)
response = requests.delete('https://api.example.com/users/123')
```

---

## Working with JSON Data

### What is JSON?

**JSON** is the modern way to structure data (like records in Pascal or data files in FORTRAN).

**Pascal Record vs JSON:**

```pascal
{ Pascal }
TYPE
  Person = RECORD
    name: STRING;
    age: INTEGER;
    city: STRING;
  END;

VAR
  user: Person;
BEGIN
  user.name := 'Alice';
  user.age := 25;
  user.city := 'Boston';
END.
```

```python
# Python with JSON (similar to Pascal record)
user = {
    "name": "Alice",
    "age": 25,
    "city": "Boston"
}

# Access fields (like Pascal dot notation)
print(user["name"])   # or user.get("name")
print(user["age"])
```

### Parsing JSON from APIs

```python
import requests
import json

# Get JSON data from API
response = requests.get('https://api.example.com/data')

# Method 1: Use .json() (easiest)
data = response.json()

# Method 2: Parse manually
data = json.loads(response.text)

# Access nested data (like nested records)
print(data["user"]["address"]["city"])
```

### JSON Arrays (Like Arrays in Classic Languages)

```fortran
C FORTRAN array
      DIMENSION TEMPS(5)
      TEMPS(1) = 72.5
      TEMPS(2) = 75.0
```

```python
# Python list from JSON
temperatures = [72.5, 75.0, 68.3, 71.2, 69.8]

# From API
response = requests.get('https://api.weather.com/temps')
temps = response.json()  # Returns: [72.5, 75.0, 68.3, ...]

# Access like FORTRAN arrays (but remember: 0-based!)
print(temps[0])  # First element (was temps(1) in FORTRAN)
```

---

## API Authentication

### Why Authentication?

APIs need to know who's calling them (like user accounts on mainframe systems).

### Common Methods

**1. API Keys (Simplest)**

```python
import requests

# Your API key (like a password)
API_KEY = "your-secret-key-here"

# Method 1: In URL parameters
url = "https://api.example.com/data"
params = {"api_key": API_KEY}
response = requests.get(url, params=params)

# Method 2: In headers (more secure)
headers = {"Authorization": f"Bearer {API_KEY}"}
response = requests.get(url, headers=headers)
```

**2. Environment Variables (Best Practice)**

Don't put API keys directly in code! Use environment variables.

```python
import os
import requests

# Read from environment (set in terminal or .env file)
API_KEY = os.getenv("MY_API_KEY")

if not API_KEY:
    print("Error: API_KEY not set!")
    exit(1)

headers = {"Authorization": f"Bearer {API_KEY}"}
response = requests.get("https://api.example.com/data", headers=headers)
```

**Setting environment variables:**
```bash
# In terminal (temporary)
export MY_API_KEY="your-key-here"

# Or in .env file (use python-dotenv library)
# MY_API_KEY=your-key-here
```

```python
# Load from .env file
from dotenv import load_dotenv
load_dotenv()  # Reads .env file

API_KEY = os.getenv("MY_API_KEY")
```

---

## Introduction to LangChain

### What is LangChain?

**LangChain** is a framework for building applications with Large Language Models (LLMs) like GPT, Claude, etc.

**Think of it as:**
- A toolkit for working with AI models
- Pre-built components for common AI tasks
- Like a library of subroutines, but for AI

### Key Concepts

**1. LLMs (Language Models)**
- The AI that generates text
- Like calling a very smart subroutine that can write, analyze, and reason

**2. Chains**
- Sequences of operations
- Like subroutine calls chained together
- Input → Step 1 → Step 2 → Output

**3. Prompts**
- Instructions you give to the AI
- Like parameters passed to a subroutine

### Installation

```bash
pip install langchain
pip install openai  # For OpenAI models
# or
pip install anthropic  # For Claude
```

### Basic LangChain Example

```python
from langchain.llms import OpenAI
import os

# Set up your API key
os.environ["OPENAI_API_KEY"] = "your-key-here"

# Create an LLM instance (like initializing a subroutine)
llm = OpenAI(temperature=0.7)

# Use it (like calling a function)
response = llm("What is the capital of France?")
print(response)
```

### Prompt Templates (Like Format Strings)

**FORTRAN Format:**
```fortran
C FORTRAN formatted output
      WRITE(6,100) NAME, AGE
100   FORMAT('Name: ', A, ' Age: ', I3)
```

**LangChain Prompt Template:**
```python
from langchain.prompts import PromptTemplate

# Define template (like FORTRAN FORMAT)
template = PromptTemplate(
    input_variables=["name", "age"],
    template="Tell me about a person named {name} who is {age} years old."
)

# Use it
prompt = template.format(name="Alice", age=25)
print(prompt)
# Output: "Tell me about a person named Alice who is 25 years old."

# Send to LLM
response = llm(prompt)
```

### Chains: Combining Steps

```python
from langchain.chains import LLMChain
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate

# Define prompt
prompt = PromptTemplate(
    input_variables=["topic"],
    template="Write a short poem about {topic}"
)

# Create chain (combines prompt + LLM)
llm = OpenAI(temperature=0.9)
chain = LLMChain(llm=llm, prompt=prompt)

# Run it (like calling a subroutine)
result = chain.run(topic="Python programming")
print(result)
```

### Chains with Multiple Steps

```python
from langchain.chains import SimpleSequentialChain

# Chain 1: Generate a topic
chain_1 = LLMChain(
    llm=llm,
    prompt=PromptTemplate(
        input_variables=["subject"],
        template="Suggest an interesting topic about {subject}"
    )
)

# Chain 2: Write about that topic
chain_2 = LLMChain(
    llm=llm,
    prompt=PromptTemplate(
        input_variables=["topic"],
        template="Write a paragraph about: {topic}"
    )
)

# Combine them (output of chain_1 → input of chain_2)
overall_chain = SimpleSequentialChain(
    chains=[chain_1, chain_2],
    verbose=True  # Shows intermediate steps
)

result = overall_chain.run("space exploration")
print(result)
```

---

## Practical Examples

### Example 1: Weather API

```python
import requests
import os

def get_weather(city):
    """Get current weather for a city"""
    api_key = os.getenv("WEATHER_API_KEY")
    url = f"http://api.openweathermap.org/data/2.5/weather"

    params = {
        "q": city,
        "appid": api_key,
        "units": "imperial"  # Fahrenheit
    }

    response = requests.get(url, params=params)

    if response.status_code == 200:
        data = response.json()
        temp = data["main"]["temp"]
        description = data["weather"][0]["description"]
        return f"{city}: {temp}°F, {description}"
    else:
        return f"Error: {response.status_code}"

# Use it
print(get_weather("Boston"))
print(get_weather("San Francisco"))
```

### Example 2: Simple Data Analysis with API

```python
import requests

def analyze_github_user(username):
    """Analyze a GitHub user's activity"""
    url = f"https://api.github.com/users/{username}"
    response = requests.get(url)

    if response.status_code == 200:
        data = response.json()

        print(f"Username: {data['login']}")
        print(f"Name: {data['name']}")
        print(f"Public Repos: {data['public_repos']}")
        print(f"Followers: {data['followers']}")
        print(f"Following: {data['following']}")

        # Calculate engagement ratio
        if data['followers'] > 0:
            ratio = data['following'] / data['followers']
            print(f"Following/Follower ratio: {ratio:.2f}")
    else:
        print(f"User not found: {response.status_code}")

# Try it
analyze_github_user("guido")  # Python's creator
```

### Example 3: LangChain Document Q&A

```python
from langchain.document_loaders import TextLoader
from langchain.indexes import VectorstoreIndexCreator
from langchain.llms import OpenAI
import os

# Set API key
os.environ["OPENAI_API_KEY"] = "your-key-here"

# Load a document (like reading a file in FORTRAN)
loader = TextLoader("my_document.txt")

# Create an index (makes it searchable)
index = VectorstoreIndexCreator().from_loaders([loader])

# Ask questions about the document
query = "What are the main points in this document?"
answer = index.query(query)
print(answer)

# Ask another question
query = "Summarize this in one sentence"
answer = index.query(query)
print(answer)
```

### Example 4: Combining API + LangChain

```python
import requests
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain
import os

# Get data from API
def get_news():
    """Fetch latest tech news"""
    url = "https://newsapi.org/v2/top-headlines"
    params = {
        "apiKey": os.getenv("NEWS_API_KEY"),
        "category": "technology",
        "pageSize": 3
    }
    response = requests.get(url, params=params)
    articles = response.json()["articles"]

    # Format for LangChain
    news_text = "\n\n".join([
        f"Title: {a['title']}\nDescription: {a['description']}"
        for a in articles
    ])
    return news_text

# Analyze with LangChain
llm = OpenAI(temperature=0.7)
template = PromptTemplate(
    input_variables=["news"],
    template="""Analyze these news articles and identify common themes:

{news}

Common themes:"""
)

chain = LLMChain(llm=llm, prompt=template)

# Run the pipeline
news = get_news()
analysis = chain.run(news=news)
print(analysis)
```

---

## Best Practices

### 1. Error Handling

Always check for errors (like checking file I/O status in FORTRAN):

```python
import requests

def safe_api_call(url):
    """API call with error handling"""
    try:
        response = requests.get(url, timeout=10)  # 10 second timeout
        response.raise_for_status()  # Raises error for 4xx/5xx
        return response.json()
    except requests.exceptions.Timeout:
        print("Request timed out!")
        return None
    except requests.exceptions.HTTPError as e:
        print(f"HTTP Error: {e}")
        return None
    except requests.exceptions.RequestException as e:
        print(f"Error: {e}")
        return None

# Use it
data = safe_api_call("https://api.example.com/data")
if data:
    print(data)
else:
    print("Failed to get data")
```

### 2. Rate Limiting

Many APIs limit how many requests you can make:

```python
import time

def make_multiple_requests(urls):
    """Make requests with rate limiting"""
    results = []
    for url in urls:
        response = requests.get(url)
        results.append(response.json())
        time.sleep(1)  # Wait 1 second between requests
    return results
```

### 3. Store API Keys Securely

**Never do this:**
```python
# BAD! Don't put keys in code
API_KEY = "sk-abc123xyz"  # ❌ NEVER!
```

**Do this instead:**
```python
# GOOD! Use environment variables
import os
API_KEY = os.getenv("MY_API_KEY")

if not API_KEY:
    raise ValueError("API_KEY not found in environment")
```

### 4. Use Sessions for Multiple Requests

More efficient when making many requests:

```python
# Less efficient
for i in range(100):
    response = requests.get(f"https://api.example.com/item/{i}")

# More efficient (reuses connection)
session = requests.Session()
for i in range(100):
    response = session.get(f"https://api.example.com/item/{i}")
session.close()
```

### 5. Parse JSON Safely

```python
# Safe JSON access
data = response.json()

# BAD: Might crash if key doesn't exist
name = data["user"]["name"]  # ❌ KeyError if missing

# GOOD: Use .get() with defaults
name = data.get("user", {}).get("name", "Unknown")  # ✓ Safe
```

---

## Quick Reference

### Common Patterns

**Basic API Call:**
```python
import requests
response = requests.get("https://api.example.com/data")
data = response.json()
```

**API Call with Parameters:**
```python
params = {"search": "python", "limit": 10}
response = requests.get("https://api.example.com/search", params=params)
```

**API Call with Authentication:**
```python
headers = {"Authorization": f"Bearer {API_KEY}"}
response = requests.get("https://api.example.com/data", headers=headers)
```

**POST Data:**
```python
data = {"name": "Alice", "age": 30}
response = requests.post("https://api.example.com/users", json=data)
```

**LangChain Basic:**
```python
from langchain.llms import OpenAI
llm = OpenAI(temperature=0.7)
response = llm("Your prompt here")
```

**LangChain with Chain:**
```python
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

template = PromptTemplate(
    input_variables=["topic"],
    template="Write about {topic}"
)
chain = LLMChain(llm=llm, prompt=template)
result = chain.run(topic="Python")
```

---

## Common Pitfalls

### 1. Forgetting Status Code Checks

```python
# BAD
response = requests.get(url)
data = response.json()  # Might fail if error!

# GOOD
response = requests.get(url)
if response.status_code == 200:
    data = response.json()
else:
    print(f"Error: {response.status_code}")
```

### 2. Hardcoding URLs

```python
# BAD
response = requests.get("https://api.example.com/v1/users/123/posts/456")

# GOOD
base_url = "https://api.example.com/v1"
user_id = 123
post_id = 456
url = f"{base_url}/users/{user_id}/posts/{post_id}"
response = requests.get(url)
```

### 3. Not Using Timeouts

```python
# BAD - might hang forever!
response = requests.get(url)

# GOOD
response = requests.get(url, timeout=10)  # 10 seconds max
```

---

## Next Steps

1. **Practice with Public APIs:**
   - GitHub API: https://api.github.com
   - OpenWeather: https://openweathermap.org/api
   - JSONPlaceholder (test API): https://jsonplaceholder.typicode.com

2. **Learn More LangChain:**
   - Document loaders (PDF, CSV, etc.)
   - Vector stores (for similarity search)
   - Agents (AI that can use tools)
   - Memory (conversations with context)

3. **Build Projects:**
   - Weather dashboard
   - GitHub profile analyzer
   - News summarizer with AI
   - Chatbot with document knowledge

---

## Resources

- **Requests documentation:** https://requests.readthedocs.io
- **LangChain documentation:** https://python.langchain.com
- **Public APIs list:** https://github.com/public-apis/public-apis
- **JSON tutorial:** https://www.json.org

---

*Remember: APIs are just modern ways to read/write data, and LangChain is a toolkit for AI. The fundamentals you learned in BASIC, FORTRAN, and Pascal still apply!*
