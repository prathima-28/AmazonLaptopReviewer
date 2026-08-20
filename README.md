# AI-Powered Product Recommendation System

An intelligent recommendation engine designed to extract, evaluate, and analyze live e-commerce product listings and reviews against user-defined preferences, constraints, and requirements.

---

## Key Features

* **Automated Product Evaluation:** Parses product details, specs, and user reviews from live e-commerce URLs (e.g., Amazon) to evaluate overall suitability.
* **LLM-Driven Personalization:** Utilizes natural language processing and custom prompt engineering to match product features with user constraints.
* **Fast Processing:** Automated data extraction and evaluation workflow completes analysis in under 2 seconds.
* **REST API Architecture:** Structured API endpoints designed for seamless integration into web interfaces and e-commerce platforms.

---

## Tech Stack

* **Language:** Python
* **AI & NLP:** LLM / OpenAI API / Prompt Engineering
* **Backend Framework:** Flask / Fast API / REST APIs
* **Data Processing & Scraping:** BeautifulSoup / Requests / Pandas

---

## Project Architecture & Workflow

1. **URL Input:** Accepts a live e-commerce product URL provided by the user.
2. **Data Extraction:** Scrapes key product details, specifications, and customer review data.
3. **Analysis Engine:** Passes extracted attributes to the LLM layer alongside user preferences and strict constraints.
4. **Recommendation Output:** Delivers a structured, real-time evaluation detailing pros, cons, and suitability scores.

---

## Getting Started

### Prerequisites

* Python 3.8 or higher
* Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/prathima-1028/Amazon-Laptop-Reviewer.git](https://github.com/prathima-1028/Amazon-Laptop-Reviewer.git)
   cd Amazon-Laptop-Reviewer
