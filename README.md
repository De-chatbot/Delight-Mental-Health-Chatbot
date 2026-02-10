# 🧠 Delight MindCare Bot 💙

**Delight MindCare Bot** is a web-based mental health chatbot designed to provide empathetic, supportive, and human-like conversations. It helps users express their emotions, identify mental and emotional states, and feel heard — without relying on external APIs.

This project was built as a **final year project** and focuses on **mental health awareness, emotional intelligence, and ethical chatbot design**.

---

## 🌟 Features

* 💬 Two-page experience (Landing page → Chat interface)
* 🧠 Detects **20 common human mental & emotional states**
* 🧍 Recognizes user names from natural sentences like:

  * *“I’m Emmanuel”*
  * *“My name is Emmanuel”*
  * *“I am Emmanuel”*
* 💙 Provides empathetic and supportive responses
* 🚨 Detects crisis/self-harm related phrases and responds safely
* ⌨️ Typing indicator for realistic conversation feel
* 🎨 Clean, responsive UI (desktop & mobile)
* ⚡ Fully static — **no API, no backend required**
* 🌍 Deployable on Render or GitHub Pages

---

## 🗂️ Project Structure

```
DelightMindCareBot/
│
├── index.html              # Landing page
├── chat.html               # Chat interface
├── style.css               # Styling (UI, animations)
├── script.js               # Main chatbot logic
│
└── data/
    ├── moods.js            # Mood detection patterns (20 moods)
    ├── responses.js        # Responses for each mood
    ├── crisis.js           # Crisis & self-harm phrases
    └── crisisResponses.js  # Safe crisis responses
```

---

## 🧠 Detected Mental & Emotional States

The chatbot can recognize and respond to emotions such as:

* Happy
* Sad
* Anxious
* Angry
* Stressed
* Lonely
* Tired
* Overwhelmed
* Hopeless
* Guilty
* Confused
* Frustrated
* Insecure
* Jealous
* Embarrassed
* Bored
* Relaxed
* Motivated
* Grateful
* Neutral (default)

---

## 🚨 Crisis Handling (Ethical Design)

Delight MindCare Bot **does not encourage self-harm**.

When crisis-related phrases are detected, the bot:

* Responds with empathy
* Encourages seeking professional or trusted help
* Avoids giving harmful instructions

> ⚠️ This chatbot is **not a replacement for professional mental health care**.

---

## 🚀 Deployment
This project is deployed as a **static site**.

### Deploy on Render
1. Push the project to GitHub
2. Go to **Render → New → Static Site**
3. Select your repository
4. Set:

   * **Build Command:** *(leave empty)*
   * **Publish Directory:** `/`
5. Deploy 🎉

---

## 🛠️ Technologies Used
* HTML5
* CSS3
* Vanilla JavaScript
* Git & GitHub
* Render (Static Hosting)

---

## 📚 Academic Purpose

This project was developed as part of a **final year academic project** titled:

> **“Design and Implementation of a Chatbot Concerned About the Mental Health of Its User”**
It demonstrates:
* Human-computer interaction
* Emotional intelligence in chatbots
* Ethical AI design
* Frontend software development

---

## 🤝 Contribution & Future Improvements
Possible future enhancements:
* Chat history storage
* Backend-based mood tracking
* User accounts
* Multilingual support
* Professional mental health resource integration

---

## 👤 Author
**Owojori Emmanuel**
Final Year Project
Department of Computer Science

---

## 📄 License
This project is for **educational purposes**.
You are free to study, modify, and improve it with proper attribution.

---
