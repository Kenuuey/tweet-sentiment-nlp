# Attention Mechanism 🧠

## 📌 Project Overview
This project introduces the **Attention mechanism**, a core component of modern sequence models like **Transformers**.  
You will learn how attention works, implement positional encodings, and build machine translation models using **RNNs with attention**.  

---

## 📂 Contents
1. **Machine Translation before Attention**  
2. **How Attention Works**  
3. **Positional Encoding**  
4. **Attention for Temporal Sequences**  
5. **Multi-Head Attention**  

---

## 🎯 Goals
- Understand limitations of vanilla RNNs for sequence tasks  
- Learn **Attention**, **Self-Attention**, and **Multi-Head Attention**  
- Implement positional encoding with sine/cosine and trainable weights  
- Build machine translation models using RNN Encoder-Decoder with attention  
- Visualize attention weights and analyze translation quality  

---

## ⚙️ Instructions
- Use **Python 3**  
- Recommended: **Jupyter Notebook** or **Google Colab** for GPU support  
- Organize notebooks clearly; store datasets in a `data/` subfolder  
- Evaluation is **human-based**  

---

## 🧠 Key Concepts

### Machine Translation before Attention
- Encoder-Decoder RNN models were used for translation  
- Limitation: the last hidden state of the encoder must summarize the entire sentence → information bottleneck  

### Attention Mechanism
- Computes relevance between **query (Q)** and **key (K)** vectors  
- Weighted sum of **value (V)** vectors forms the decoder hidden state  
- Scaled dot-product attention formula:  
  \[
  \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right) V
  \]  
- **Multi-Head Attention**: multiple attention heads learn different relationships in parallel  

### Positional Encoding
- Addresses loss of word order information in attention models  
- Methods:  
  - **Sine & Cosine functions**  
  - **Trainable positional embeddings**  

### Attention for Temporal Sequences
- Self-attention may access “future” events → risk of **data leakage**  
- Mask future tokens with \(-\infty\) to prevent it  

---

## 📂 Tasks

### Data Preparation
- Load dataset of English baby names and Russian translations  
- Create **letter dictionaries** for English and Russian  
- Encode names  
- Split dataset: **train/valid/test = 80/10/10%**  

### RNN Encoder
- Train 1-layer GRU or LSTM encoder on English names  
- Use **early stopping** on validation metric  
- Generate sample names  

### RNN Machine Translation
- Use trained encoder  
- Train RNN decoder for Russian translation  
- Loss: next-letter prediction  
- Evaluation:  
  - Plot training/validation loss  
  - Translate examples and check realism  
  - Compute **perplexity** on test set  

### Attention Machine Translation
- Implement **decoder with attention** (no built-in library)  
- Train and evaluate using the same steps as RNN MT  
- Compare results with RNN MT  

### Positional Encoding
- Implement **sine/cosine encoding** and **trainable weights**  
- Train encoder and attention decoder with both methods  
- Visualize learned positional embeddings  
- Compare pros/cons  

### Multi-Head Attention
- Implement **3 attention heads**  
- Visualize attention matrices during training  
- Train translation model  
- Analyze attention patterns (e.g., diagonal shifts in some heads)  

---

## 🎁 Bonus Part
- Implement simplified **Transformer** for name translation  
- Convert names to n-grams and evaluate with **BLEU metric**  

---

## 📚 References
- “Attention is All You Need”, Vaswani et al., 2017  
- BERT, GPT, DALL-E architectures  
- Masked attention and Transformer tutorials  

---

## 💡 Feedback
Please leave feedback to help improve the project experience.
