# AI Math Assistant with LangChain

A simple AI agent built using LangChain tool calling.

## Features

- Addition
- Subtraction
- Multiplication
- Division
- Natural language interaction

## Project Structure

```
ai-math-assistant/
│
├── main.py
├── tools.py
├── requirements.txt
├── README.md
├── .gitignore
├── .env
└── .env.example
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ai-math-assistant.git
```

Move into the folder:

```bash
cd ai-math-assistant
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a .env file:

```text
OPENAI_API_KEY=your_api_key_here
```

Run:

```bash
python main.py
```

## Example

Input:

```
Add 25 and 15 then multiply by 2
```

Output:

```
80
```

## Built With

- Python
- LangChain
- OpenAI