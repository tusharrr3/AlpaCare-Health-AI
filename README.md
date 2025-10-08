# AlpaCare-Health-AI
AlpaCare – A medical instruction assistant fine-tuned using LoRA on TinyLlama (&lt;7B) with PyTorch and Hugging Face.
📋 Project Overview

This project is called AlpaCare Medical Instruction Assistant.
It is a safe, non-diagnostic AI assistant fine-tuned on the lavita/AlpaCare-MedInstruct-52k dataset using the TinyLlama 1.1B model.
The system gives medical instruction-based guidance only for educational purposes.
Every output includes the disclaimer —

“⚠️ This is for educational purposes only. Please consult a qualified clinician.”

I used LoRA (Low-Rank Adaptation) and PEFT for fine-tuning in Google Colab to reduce GPU usage and training cost.

🧩 Architecture & Approach

Base Model: TinyLlama/TinyLlama-1.1B-Chat-v1.0

Fine-tuning Method: LoRA using PEFT

Frameworks: PyTorch, Transformers, PEFT, TRL, BitsAndBytes

Dataset: lavita/AlpaCare-MedInstruct-52k

Training Platform: Google Colab GPU (T4/A100)

Steps followed:

Loaded and cleaned the dataset.

Split into train, validation, and test (90/5/5).

Loaded TinyLlama model and prepared for LoRA fine-tuning.

Trained for 1 epoch using Colab GPU.

Saved adapter and tokenizer files.

Tested using inference prompt.

⚙️ How to Run the Project
🧪 On Google Colab

Open app.ipynb in Google Colab.

Login with your Hugging Face token:

from huggingface_hub import login
login("your_token_here")


Run all cells step-by-step to reproduce training and inference.

💻 Run Locally (for inference only)
git clone https://github.com/<your-username>/AlpaCare-Health-AI.git
cd AlpaCare-Health-AI
pip install -r requirements.txt
python inference.py

📦 Dependencies

Add these in requirements.txt:

torch
transformers
datasets
peft
trl
bitsandbytes
huggingface-hub
accelerate

📊 Dataset Information

Dataset Name: lavita/AlpaCare-MedInstruct-52k
Size: 52k medical instruction–response pairs
Purpose: Educational medical instruction generation
Split Used: Train (90%), Validation (5%), Test (5%)
Source: Hugging Face Datasets

🧩 Sample Input & Output

Input Prompt:

I am having fever, what should I do now?


Output:

You should rest, stay hydrated, and monitor your temperature.
Avoid self-medication unless prescribed.
⚠️ This is for educational purposes only — please consult a qualified clinician.

🧠 Key Tools and Technologies Used

TinyLlama 1.1B model → lightweight and efficient

LoRA + PEFT → parameter-efficient fine-tuning

Hugging Face Transformers → model loading & tokenization

PyTorch → training backend

Google Colab GPU → free GPU acceleration



✅ Expected Output 
i am having fever what to do now 
result - If you're experiencing fever, it's essential to seek medical attention immediately. If you have symptoms like headache, chills, muscle pain, or difficulty breathing, seek immediate medical help. If you're experiencing severe symptoms like confusion, irritability, or severe headache, seek emergency care immediately.

If you're experiencing a fever and have any of these symptoms, it's essential to seek medical attention as soon as possible. Consult a healthcare 

The assistant gives safe medical instructions only — no diagnosis or prescriptions.
All responses end with a medical disclaimer to ensure safety compliance.
