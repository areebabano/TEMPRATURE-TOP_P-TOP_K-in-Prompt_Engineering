# 🎛 Understanding Temperature, Top-k, and Top-p in Prompt Engineering

When working with Large Language Models (LLMs) like GPT, three key parameters control how **creative or deterministic** the outputs are:

- **Temperature**  
- **Top-k**  
- **Top-p (Nucleus Sampling)**  

This guide explains what they mean, how they affect outputs, and when to use them.

---

## 🔹 1. Temperature
**Definition:**  
Controls the **randomness** of the model’s output.  

- **Low Temperature (0.0–0.3):**  
  - Deterministic, safe, and repetitive.  
  - Same prompt → same answer almost every time.  
  - Best for: *coding, facts, math, legal, finance*.  

- **High Temperature (0.7–1.0+):**  
  - Creative, diverse, less predictable.  
  - Same prompt → different answers.  
  - Best for: *story writing, brainstorming, marketing*.  

**Example Prompt:**  
> “Write a short tagline for a coffee shop.”  

- Temp = 0.2 → “Fresh coffee every morning.”  
- Temp = 0.9 → “Awaken your soul, one sip at a time.”  

---

## 🔹 2. Top-k
**Definition:**  
Restricts the model to choosing the next word from the **top k most likely options**.  

- **Low k (e.g., 5):**  
  - Only the top 5 candidates are considered.  
  - Output is more predictable.  

- **High k (e.g., 50+):**  
  - Many candidates are considered.  
  - Output is more diverse and surprising.  

**Example Prompt:**  
> “The cat is ...”  

- k = 5 → “sleeping, on the mat, black, running, cute.”  
- k = 100 → “watching TV, planning world domination, writing a poem.”  

---

## 🔹 3. Top-p (Nucleus Sampling)
**Definition:**  
Instead of a fixed number (k), the model chooses from words that **together cover a probability mass of p**.  

- **Low p (e.g., 0.3):**  
  - Only the most probable words (30%) are used.  
  - Very safe, predictable output.  

- **High p (e.g., 0.9):**  
  - Words covering 90% probability are used.  
  - More creative, allows less likely words too.  

**Example Prompt:**  
> “The cat is ...”  

Probabilities of next word:  
- sleeping (40%), cute (25%), black (15%), running (10%), flying (5%), cooking (5%)  

- p = 0.3 → only “sleeping” considered → Output: *“The cat is sleeping.”*  
- p = 0.9 → {sleeping, cute, black, running} → Multiple variations possible  
- p = 1.0 → all words considered, even rare ones like “flying” or “cooking”  

---

## 🔹 Difference Between Them

| Parameter     | Controls What?              | Low Value Effect                 | High Value Effect                |
|---------------|-----------------------------|----------------------------------|----------------------------------|
| **Temperature** | Randomness/creativity       | Predictable, repetitive output   | Diverse, creative output         |
| **Top-k**       | Fixed number of word choices | Limited, safe                    | Wide variety, sometimes off-track|
| **Top-p**       | Probability mass of words   | Only most likely words           | More options, including rare ones|

---

## 🔹 When to Use Which?

- **Coding / Math / Facts:**  
  - Temperature = 0.0–0.3  
  - Low Top-k / Low Top-p  

- **Content Writing / Marketing:**  
  - Temperature = 0.7–1.0  
  - High Top-k / High Top-p  

- **Brainstorming / Idea Generation:**  
  - Temperature = 0.8–1.2  
  - High Top-k, Top-p ~0.9  

- **Summarization:**  
  - Temperature = 0.2–0.5  
  - Top-p ~0.5  

---

## 🔹 Analogy (Real-Life Example)

- **Temperature** = How adventurous you are when choosing food.  
- **Top-k** = You only check the *Top 5 restaurants* in town.  
- **Top-p** = You only check restaurants that *90% of people usually prefer*.  

---

✅ In short:  
- Use **Temperature** to control *creativity*.  
- Use **Top-k** to limit output to *a fixed number of top words*.  
- Use **Top-p** to limit output to *the most probable set of words*.  
