🖼️ AI Image Caption Generator

📌 Overview

This project is a web-based application that generates descriptive captions for images using a vision-language model. It allows users to upload an image and receive multiple AI-generated captions, along with options to refine them using language models.

The application is built with an interactive UI using Streamlit and leverages deep learning models for image understanding and caption generation.

🚀 Features

Upload an image and generate multiple captions automatically

Improve captions using AI (e.g., funny, poetic, descriptive styles)

Interactive chat-based interface

Download captions in TXT or JSON format

Simple and user-friendly UI

🧰 Technologies Used

Python

Streamlit

Hugging Face Transformers

PyTorch

Pillow (PIL)

Streamlit Chat

📸 Demo Screenshots
🔹 Upload Interface

![Upload Screenshot](assets/Screenshot 2025-09-30 190725.png)

🔹 Caption Output

![Caption Output](assets/Screenshot 2025-09-30 190655.png)

🔹 Full Interface

![Full Interface](assets/Screenshot 2025-09-30 190314.png)

🛠️ How to Run the Project
1️⃣ Clone the Repository
git clone https://github.com/PriyaDharsini-Kosuru/AI_Image_Caption_Generator.git
cd AI_Image_Caption_Generator
2️⃣ Set Up Virtual Environment
python -m venv venv
3️⃣ Activate Environment

Windows

venv\Scripts\activate

Mac/Linux

source venv/bin/activate
4️⃣ Install Dependencies
pip install -r requirements.txt
5️⃣ Run the Application
streamlit run app.py
🌐 Access the App

After running, open your browser and go to:

http://localhost:8501
🧠 How It Works

The uploaded image is processed using a vision-language model.

The model extracts features from the image.

A caption is generated based on visual content.

GPT-2 is optionally used to refine or enhance captions.

📂 Project Structure
AI_Image_Caption_Generator/
│── app.py
│── requirements.txt
│── assets/
│   ├── screenshots
│── README.md
🧠 Learning Outcomes

Understanding of image captioning using deep learning

Working with Hugging Face transformer models

Integration of vision and language models

Building interactive web applications using Streamlit

Handling user input and dynamic content rendering

⚠️ Note

This project is focused on learning and exploring AI-based image captioning techniques and building an end-to-end application.
