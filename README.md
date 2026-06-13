<div align="center">
  <a href="https://youtu.be/mtY-Q4972h0">
    <img src="https://img.youtube.com/vi/mtY-Q4972h0/0.jpg" alt="MiniMax M3 Weights Dropped: The 428B Open Source Beast is HERE!">
  </a>
  <h3>📺 <a href="https://youtu.be/mtY-Q4972h0">Watch the full video on YouTube</a></h3>
</div>

# MiniMax M3 Weights Dropped: The 428B Open Source Beast is HERE!

[![Model: MiniMax-M3](https://img.shields.io/badge/Model-MiniMax--M3-blueviolet?style=for-the-badge&logo=ai)](https://www.minimax.io/blog/minimax-m3)
[![Hugging Face GGUF](https://img.shields.io/badge/Hugging%20Face-GGUF%20Unsloth-orange?style=for-the-badge&logo=huggingface)](https://huggingface.co/unsloth/MiniMax-M3-GGUF)
[![Platform: Agent Web](https://img.shields.io/badge/Platform-agent.minimax.io-06b6d4?style=for-the-badge&logo=google-cloud)](https://agent.minimax.io)

Welcome to the documentation and setup guide for the **MiniMax-M3** model demo video! This repository serves as a landing page for the demo, showing how MiniMax-M3 functions as an autonomous data scientist and frontend engineer to turn raw data into interactive web interfaces.

---

## 🔗 Official Resources

*   **📰 Official Blog Announcement:** [MiniMax M3 Blog Post](https://www.minimax.io/blog/minimax-m3) — Read about the model architecture, training, and capabilities.
*   **🤗 Download GGUF Weights:** [Unsloth MiniMax-M3-GGUF on Hugging Face](https://huggingface.co/unsloth/MiniMax-M3-GGUF) — Get optimized GGUF quantized models for local deployment.
*   **🌐 Live Cloud Playground:** [agent.minimax.io](https://agent.minimax.io) — Try the model directly in the browser via the official MiniMax chat agent interface.

---

## 🛠️ How to Test MiniMax-M3

You can test this model in two primary ways: **locally** using Ollama and the GGUF weights, or **in the cloud** via the official web agent.

### 1️⃣ Local Deployment: Run GGUF inside Ollama

To run MiniMax-M3 locally on your machine, you can import the GGUF file into [Ollama](https://ollama.com) using a custom `Modelfile`.

#### Step A: Download the GGUF
Download your preferred quantization (e.g., `MiniMax-M3-Q4_K_M.gguf`) from the [Hugging Face Repository](https://huggingface.co/unsloth/MiniMax-M3-GGUF/tree/main).

#### Step B: Create a `Modelfile`
In the directory where you downloaded the GGUF file, create a plain text file named `Modelfile` (no file extension) and add the following contents:

```dockerfile
# Point to your downloaded GGUF file path
FROM ./MiniMax-M3-Q4_K_M.gguf

# Set the temperature and system prompt parameters (optional, adjusts creativity)
PARAMETER temperature 0.7
PARAMETER stop "<|im_end|>"

# Define a system prompt to guide the assistant
SYSTEM """
You are MiniMax-M3, a state-of-the-art coding and reasoning assistant. Help the user solve programming, data science, and analytical tasks with structured, clean, and highly performant output.
"""
```

#### Step C: Build and Run the Model
Open your terminal/command prompt and run the following command to create the model in Ollama:

```bash
ollama create minimax-m3 -f Modelfile
```

Once built, launch the model interactively:

```bash
ollama run minimax-m3
```

---

### 2️⃣ Cloud Playground: Use the Live Web Agent

If you don't want to run the model locally, you can test it directly:
1. Navigate to [agent.minimax.io](https://agent.minimax.io).
2. Create a free account or log in.
3. Start prompting the agent. You can upload datasets (like CSV files) directly into the chat box to perform autonomous data analysis and code generation.

---

## 📊 YouTube Demo: Autonomous Dashboard Generator

In our YouTube video, we showcase MiniMax-M3's advanced context understanding and UI design skills by feeding it a real-world dataset and letting it build a fully functioning dashboard from scratch.

### 📁 The Dataset
*   **Name:** `wc_all_matches.csv`
*   **Source:** [Kaggle FIFA World Cup Complete Dataset (1930 - 2026)](https://www.kaggle.com/datasets/kulkarniparth09/fifa-world-cup-complete-dataset-19302026/data?select=wc_all_matches.csv) (Download the `wc_all_matches.csv` file).
*   **Description:** Match-level statistics for historic World Cup games (1930 - 2022). It includes 11 columns: `year`, `stage`, `team1`, `score1`, `score2`, `team2`, `venue`, `city`, `country`, `date`, and `notes` (annotations for upsets, shootouts, etc.).

### 💬 The Demo Prompt
Copy and paste this prompt into the MiniMax-M3 agent along with your CSV file to replicate the demo:

```text
Act as an autonomous data scientist and frontend engineer to showcase your advanced context reasoning and visual coding capabilities; read the attached wc_all_matches.csv file, extract the most compelling historical insights, and compile everything into a single, standalone HTML file. Build a highly creative, interactive, and visually stunning multi-panel dashboard using Tailwind CSS and Chart.js via CDN, embedding your analyzed data directly into the JavaScript to make it completely self-contained and ready to open instantly in any browser.
```

### 🏆 Key Takeaways from the Demo
*   **Context Parsing:** The model reads and parses custom schema CSV files without prior training on the specific file layout.
*   **Code Generation:** It writes a single self-contained HTML page containing structured CSS styles (using Tailwind CSS) and charting libraries (like Chart.js).
*   **Data Aggregation:** The generated JavaScript parses and structures the data internally to populate charts, selectors, and summary cards.

---

## 🏷️ Keywords
`MiniMax M3`, `428B LLM`, `Open Source AI`, `Ollama GGUF`, `Unsloth GGUF`, `Autonomous Agent`, `Data Science Dashboard`, `Tailwind CSS`, `Chart.js`, `Interactive Web Dev`, `Web UI Generator`, `Local LLM Setup`
