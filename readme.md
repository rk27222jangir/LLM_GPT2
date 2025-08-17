# 🧠 GPT-2 from Scratch (Transformer Implementation)

This project implements a **mini GPT-2 style Transformer** completely from scratch using **PyTorch**, inspired by *LLMs from Scratch* by Sebastian Raschka.  
It demonstrates the full pipeline of **dataset preparation, model implementation, training, and text generation**, while serving as an educational resource to understand GPT internals.


[model pth file](https://drive.google.com/file/d/1tjcWSp0rA-Uff7OWnQ8B6fQocbtMOtpk/view?usp=sharing)
 download the model_and_optimizer.pth file from here

 ---

## ⚙️ Setup
1. The trained model checkpoint (`model_and_optimizer.pth`) is too large to upload directly.  
   - You can find the download link [here](https://drive.google.com/file/d/1tjcWSp0rA-Uff7OWnQ8B6fQocbtMOtpk/view?usp=sharing).  
   - After downloading, place it in inside the folder.  
   - Then you can load it directly in the notebook.  

2. The implementation and training of the mini GPT are in:  
   - **`GPT2_Scratch_with_Transformer.ipynb`** → Full model implementation, training, and generation.

3. My personal learning notes and theory from *Building LLMs from Scratch* are in:  
   - **`Learning.ipynb`** → Contains short notes and step-by-step understanding.

---

## 📌 Project Overview
- Implements a **GPT-style Transformer model** from scratch using PyTorch.  
- Trained on the text dataset **“The Verdict”**.  
- Covers **tokenization, dataset creation, model architecture, training loop, and text generation**.  
- Acts as a hands-on way to understand the **mechanics of modern LLMs**.  

---

## 🛠️ Libraries Used
- **torch** → Model building & training  
- **tiktoken** → GPT-2 tokenizer  
- **numpy** → Numerical operations  
- **os, urllib** → Data loading utilities  

---

## 🔑 Key Features
- **Custom Dataset & Dataloader** for sequence modeling  
- **Transformer Components Implemented:**
  - Token & Positional embeddings  
  - Multi-head masked self-attention mechanism  
  - Feedforward network with residual connections & LayerNorm  
  - **12-layer Transformer architecture (mini GPT-2 style)**  
- **Training Loop** with CrossEntropyLoss & Adam optimizer  
- **Text Generation** using autoregressive sampling  
- **Advanced sampling techniques (top-k, top-p nucleus sampling)**.

---

## 📂 Repository Structure
- `GPT2_Scratch_with_Transformer.ipynb` → Model implementation, training & generation  
- `Learning.ipynb` → Notes & learnings from *Building LLMs from Scratch*  

---

## ▶️ How to Run
1. Install dependencies:
   ```bash
   pip install torch tiktoken ```
2. Run the notebook step by step:
``` python 
jupyter notebook GPT2_Scratch_with_Transformer.ipynb
 ```
3. Alternatively, load the [pre-trained model](https://drive.google.com/file/d/1tjcWSp0rA-Uff7OWnQ8B6fQocbtMOtpk/view?usp=sharing):
- Download model_and_optimizer.pth.
- Place it inside folder.
- In the notebook to load weights instead of training from scratch.


## Future Improvements

- Train on larger datasets (WikiText, OpenWebText).
- Implement checkpoint saving/loading for longer training runs.
- Scale model depth/width for more powerful GPT variants.