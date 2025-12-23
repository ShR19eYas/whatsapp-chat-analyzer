# WhatsApp Chat Analyzer 📊💬

A Streamlit-based web application that analyzes exported WhatsApp chat data and provides meaningful insights using Python and NLP techniques.

---

## 🔍 Features
- Total messages, words, links, and media statistics
- Most active users in group chats
- Daily and monthly activity timelines
- Emoji usage analysis
- Word cloud generation
- Hinglish stop-word filtering for improved text analysis

---

## 🛠️ Tech Stack
- Python
- Streamlit
- Pandas
- Matplotlib & Seaborn
- Natural Language Processing (NLP)

---

## 🚀 How It Works
1. Export a WhatsApp chat (without media) from your phone
2. Upload the `.txt` chat file into the application
3. Choose overall or user-specific analysis
4. Instantly view interactive insights and visualizations

---

## 📁 Project Structure
```
├── app.py                 # Streamlit application
├── helper.py              # Analysis & visualization logic
├── preprocessor.py        # Chat preprocessing and cleaning
├── stop_hinglish.txt      # Custom Hinglish stop words
├── requirements.txt
├── Procfile
├── setup.sh
```

---

## ▶️ Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

---

## 🌐 Deployment
- **Local Deployment:** Streamlit  
- **Production Deployment:** Heroku (removed due to pricing constraints)

---

## 📌 Use Cases
- Social behavior analysis
- Group chat engagement insights
- NLP practice on real-world textual data

---

## 👤 Author
**Shreyas Tirwadkar**  
GitHub: https://github.com/ShR19eYas  
LinkedIn: https://linkedin.com/in/shreyas-tirwadkar-8a395332a
