# WhatsApp Chat Analyzer 📊

An interactive web application designed to provide deep insights into WhatsApp conversations. Whether it's a busy group chat or a private one-on-one conversation, this tool analyzes communication trends, active participants, and frequently used language.

## 🚀 Features
- **Overall Statistics:** Total messages, words, media shared, and links shared.
- **WordCloud:** A visual representation of the most frequently used words in the chat.
- **Emoji Analysis:** Identify the most commonly used emojis and their distribution.
- **Timeline Analysis:** (Optional) Monthly and daily activity maps to see when the chat was most active.
- **Member-specific Analysis:** Filter data to see stats for a single person or the entire group.

## 🛠️ Tech Stack
- **Language:** Python
- **Framework:** Streamlit (Web UI)
- **Libraries:** Pandas (Data Manipulation), Matplotlib/Seaborn (Visualization), WordCloud, URLExtract, Emoji.

## 📂 Project Structure
- `app.py`: The main entry point for the Streamlit application.
- `preprocessor.py`: Contains the logic for cleaning and parsing raw WhatsApp text data.
- `helper.py`: Functions for generating statistics, wordclouds, and emoji dataframes.
- `requirements.txt`: List of Python dependencies.
- `notebook.ipynb`: The original Exploratory Data Analysis (EDA) conducted in Google Colab.

## 📋 How to Use
1. **Export Chat:** Open WhatsApp on your phone -> Go to a chat -> Settings -> Export Chat -> **Without Media**.
2. **Setup:** Clone this repository and install dependencies:
   ```bash
   pip install -r requirements.txt
