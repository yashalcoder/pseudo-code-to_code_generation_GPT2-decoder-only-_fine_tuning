

# 🤖 Pseudo-code to C++ Code Generation (GPT-2 / LLaMA)

## 📌 Overview

This project fine-tunes a **decoder-only language model** (such as **GPT-2** or **LLaMA**) to automatically translate **structured pseudo-code** into **executable C++ programs**.
The objective is to build a model that can understand algorithmic logic written in pseudo-code and generate equivalent, syntactically correct, and logically consistent **C++ source code**.

---

## 📂 Dataset

**Source:** [SPOC Dataset – GitHub](https://github.com/sumith1896/spoc)

Each record contains:

* **Pseudo-code:** A structured natural language description of the logic.
* **Code:** The corresponding implementation, which can be adapted to C++.

Original dataset contains Python programs, which are reformatted into equivalent **C++ style code** during preprocessing.

---

## 🧩 Objective

Fine-tune a **decoder-only model** (GPT-2 or LLaMA) to perform **pseudo-code → C++ code generation**.
The generated output should:

* Follow **C++ syntax** and **best practices**.
* Produce **logically equivalent** code to the pseudo-code description.
* Be deployable via a simple **Streamlit or Gradio interface** for live testing.

---

## ⚙️ Project Structure

```
📁 PseudoCode-to-CPP-Generation
│
├── preprocessing.py          # Clean and align pseudo-code and C++ code pairs
├── tokenize_data.py          # Tokenization and formatting for GPT-2 / LLaMA
├── train_gpt2.py             # Fine-tuning with Causal LM objective
├── evaluate.py               # BLEU, CodeBLEU, and human evaluation
├── app.py                    # Streamlit/Gradio interface for generation
├── requirements.txt          # Dependencies
└── README.md                 # Project documentation
```

---

## 🚀 Workflow

### 1. **Preprocessing**

* Load pseudo-code and its C++ equivalent.
* Remove comments and normalize indentation.
* Convert Python-like examples to valid C++ structure.
* Align each pseudo-code block with its target C++ code.

**Example:**

```
Pseudo-code:  
Input a number n  
If n is even, print “Even”, otherwise print “Odd”.

Converted Training Pair:
#include <iostream>
using namespace std;
int main() {
    int n;
    cin >> n;
    if (n % 2 == 0)
        cout << "Even";
    else
        cout << "Odd";
    return 0;
}
```

---

### 2. **Tokenization**

* Use **GPT-2 tokenizer** for consistent token mapping.
* Add special tokens to separate pseudo-code and C++ sections:

  ```
  <|startoftext|> PSEUDOCODE: read number n; check even or odd
  CODE: #include <iostream> ... <|endoftext|>
  ```

---

### 3. **Fine-Tuning**

* Fine-tune GPT-2 / LLaMA using the **Causal Language Modeling** objective.
* Optimizer: **AdamW**
* Learning rate: `5e-5`
* Batch size: `4–8`
* Early stopping based on validation loss
* Training for multiple epochs until convergence

---

### 4. **Evaluation**

Evaluate model performance using:

* **BLEU Score** – Token-level overlap between generated and target code
* **CodeBLEU** – Considers structure, syntax, and semantic similarity
* **Human Evaluation** – Measures code readability and correctness

---

## 📊 Evaluation Metrics

| Metric               | Description                                         |
| -------------------- | --------------------------------------------------- |
| **BLEU**             | N-gram overlap between generated and reference code |
| **CodeBLEU**         | Enhanced BLEU considering AST and syntax patterns   |
| **Human Evaluation** | Judges logical correctness and readability          |

---

## 🧪 Example Output

**Input (Pseudo-code):**

```
Initialize variable sum = 0
For each number from 1 to n:
    Add number to sum
Print sum
```

**Generated C++ Code:**

```cpp
#include <iostream>
using namespace std;

int main() {
    int n, sum = 0;
    cin >> n;
    for (int i = 1; i <= n; i++) {
        sum += i;
    }
    cout << sum;
    return 0;
}
```

---

## 💻 Real-Time Interface

A **Streamlit or Gradio interface** enables real-time pseudo-code to C++ conversion.

**Streamlit example:**

```bash
streamlit run app.py
```

**Gradio example:**

```python
import gradio as gr
from transformers import GPT2LMHeadModel, GPT2Tokenizer

def generate_code(pseudocode):
    inputs = tokenizer(f"<|startoftext|>{pseudocode}<|endoftext|>", return_tensors="pt")
    outputs = model.generate(**inputs, max_length=300)
    return tokenizer.decode(outputs[0], skip_special_tokens=True)

gr.Interface(fn=generate_code, inputs="textbox", outputs="textbox").launch()
```

---

## 💾 Deliverables

* ✅ Preprocessing of pseudo-code → C++ code pairs
* ✅ Tokenization and formatting
* ✅ Fine-tuned GPT-2 / LLaMA model
* ✅ Evaluation using BLEU, CodeBLEU, and Human assessment
* ✅ Streamlit or Gradio interface for real-time C++ code generation

---

## 🛠️ Dependencies

Install dependencies:

```bash
pip install transformers datasets torch sentencepiece gradio streamlit evaluate nltk
```

---

## ▶️ How to Run

### 🧮 Training

```bash
python train_gpt2.py
```

### 📈 Evaluation

```bash
python evaluate.py
```

### ⚡ Interface

```bash
streamlit run app.py
```

or

```bash
python app.py
```

---

## 📚 References

* [SPOC Dataset (Structured Pseudo-Code to Code)](https://github.com/sumith1896/spoc)
* [Code Generation from Pseudo-Code with Language Models – ArXiv 2019](https://arxiv.org/pdf/1906.04908)
* [Hugging Face Transformers Docs](https://huggingface.co/transformers/)

---

## ✨ Author

**Yashal Rafique**
🎓 Fine-tuned GPT-2 for **Pseudo-code → C++ Code Generation**
📧 yashalrafique@gmail.com

---
