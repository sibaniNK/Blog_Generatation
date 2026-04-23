# Blog Generator 🚀

A state-of-the-art AI-powered technical blog generator that automates blog post creation, research integration, and image generation. Built with LangChain, Hugging Face, and Tavily Search, this tool streamlines content creation while maintaining technical rigor.

---

## 🧠 Key Features

* **AI-Driven Content Creation:** Uses LLMs (e.g., Llama-3.3-70B) to draft blog sections.
* **Smart Research Integration:** Leverages Tavily Search to fetch up-to-date information and deduplicate sources.
* **Image Generation:** Automatically creates minimalist illustrations for technical sections using Replicate's image API.
* **Modular Architecture:** Supports custom topics, audiences, and blog kinds (e.g., explainers, tutorials).
* **Publication-Ready Output:** Generates Markdown files with embedded images and sourced citations.

---

## 🛠️ Setup Requirements

### Python

* Python 3.9+ (ensure it's installed)

### Install Dependencies

```bash
pip install langchain langchain-community langchain-groq tavily-search huggingface-hub
```

### Environment Variables

```bash
export HF_TOKEN=your-token-here
```

### Project Structure

```
Blog_generator/
├── blog_image_insert.ipynb      # Core notebook logic
├── images/                      # Output directory for generated images
└── README.md                    # This file
```

---

## 📝 How It Works

### 1. Topic Selection

Define a topic (e.g., **"AI Harness Engineering"**)

### 2. Plan Generation

The system:

* Determines if research is needed (closed-book, hybrid, or open-book mode)
* Generates a plan with sections, bullets, and word counts

### 3. Research Phase

* Fetches relevant sources via Tavily

### 4. Content Creation

Writes Markdown sections with:

* Actionable bullet points
* Code snippets (if required)
* Embedded images (when needed)

### 5. Output

Produces a fully formatted `.md` file with:

* Section headers
* Images stored in `images/`
* Source citations (if applicable)

---


---

## 📚 Example Output

```md
# AI Harness Engineering

## Introduction to AI Harness Engineering

AI harness engineering refers to the process of designing, developing, and deploying AI systems that effectively leverage data sources and algorithms.

- AI harness engineering enables scalable, reliable AI integration with existing infrastructure.
- Applications include NLP, computer vision, and predictive analytics across healthcare and finance.

![illustration](images/AI_Harness_Engineering.png)

## Research Integration

Leveraging [Tavily Research](https://www.example.com/source1) and [Hugging Face models](https://huggingface.co/):

- Keep dependencies updated.
- Prioritize authoritative sources like company docs or arXiv papers.
```

---

## 📌 Notes

* A lightweight LLM is used by default to stay within token limits, but you can substitute any high-quality model.
* This implementation utilizes the open-source Qwen model for illustration generation.
* You may opt for more advanced models such as Gemini Nano Banana or OpenAI's Image 2.0 for better results.

---
