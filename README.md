# GPT-3.5 LLM-Based AI Chatbot for Conversational Order Processing

## Overview

This project implements an AI-powered conversational chatbot for pizza ordering using a Large Language Model (LLM), specifically GPT-3.5, with additional NLP support from Hugging Face. The system enables natural language interactions for menu selection, order customization, delivery detail collection, and a simulated payment process.

It also incorporates customer feedback handling, allowing users to provide reviews that are analyzed for basic sentiment (positive/negative). The project demonstrates how LLMs and fine-tuning techniques can be applied to build context-aware conversational systems for food ordering and user interaction analysis.

---

## Features

* Conversational pizza ordering using natural language
* Menu-based selection and customization (size, toppings, etc.)
* Delivery information collection (address, contact details)
* Simulated payment workflow
* Customer review handling with sentiment analysis
* Structured order output generation (JSON format)
* Integration with Hugging Face NLP tools
* Fine-tuned behavior for improved response accuracy

---

## Tech Stack

* Python
* OpenAI GPT-3.5 (LLM)
* Hugging Face (NLP models / pipelines)
* Jupyter Notebook

---

## Chatbot Workflow

1. Greet the customer
2. Display menu options
3. Take order and customization details
4. Ask for pickup or delivery
5. Collect delivery information (if applicable)
6. Summarize the order
7. Collect payment (simulated)
8. Accept customer review and analyze sentiment
9. Generate structured order output

---

## How to Run

1. Clone the repository

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Add your API key

   * Create a `.env` file
   * Add your OpenAI API key

4. Run the notebook or script

   ```bash
   jupyter notebook
   ```
---
