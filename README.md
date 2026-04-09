# Terminal-Trans-NMT

**Terminal-Trans-NMT** is a lightweight, high-performance terminal utility designed to provide instant Chinese translations of software errors and warnings. Unlike heavy LLM-based solutions, this tool uses **Neural Machine Translation (NMT)**, specifically optimized for the **Apple M5 chip**, ensuring minimal battery drain and sub-50ms latency.

---

## 🚀 Why NMT for Learning?

Traditional LLMs are resource-heavy and often "hallucinate" explanations. This project utilizes **Argos Translate**, an open-source NMT engine that acts as a "Bilingual Assistant" rather than a crutch:
* **Speed:** Instantaneous translation (sub-50ms) keeps you in the flow.
* **Dual-Language View:** Always displays original English alongside Chinese to build technical vocabulary.
* **M5 Efficiency:** Uses ~200MB of RAM; perfectly utilizes the M5's efficiency cores without heating up your machine.

---

## 🛠️ Features

* **Cognitive Load Reduction:** Simplifies complex tracebacks into clear Chinese context while keeping the "searchable" English error intact.
* **Technical Glossary Protection:** A pre-processing layer ensures terms like `NoneType`, `Boolean`, and `Traceback` stay in English or use standard industry translations.
* **Contextual Learning:** Helps beginners bridge the gap between their native language and the "Language of Code."
* **Offline Privacy:** 100% local. No data leaves your MacBook.

---

## 📦 Installation

### Prerequisites
* **MacOS** (Optimized for Apple Silicon M1-M5)
* **Python 3.10+** (Conda/Miniconda recommended)

### Setup
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/terminal-trans-nmt.git](https://github.com/yourusername/terminal-trans-nmt.git)
   cd terminal-trans-nmt

### Install Dependencies
  ```
  pip install argostranslate
  ```
### Initialize Models
The first run will automatically fetch the English-to-Chinese NMT packages (~150MB).

### Usage:
```
The first run will automatically fetch the English-to-Chinese NMT packages (~150MB).
```

### Output Example:
``` The first run will automatically fetch the English-to-Chinese NMT packages (~150MB).```
