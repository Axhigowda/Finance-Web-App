# 💰 Finance Web App

A stock trading simulator built with **Flask**, **SQLite**, and **Jinja2 templates**, inspired by the CS50 Finance problem set.  
This app allows users to create an account, get stock quotes in real time, buy/sell stocks, and track their portfolio performance — all with virtual money.

---

## 🚀 Features

- 🔐 **User Authentication** – Register and log in securely  
- 📈 **Stock Quotes** – Search and view real-time stock prices  
- 💵 **Virtual Trading** – Buy and sell stocks with in-game cash  
- 📊 **Portfolio Dashboard** – View current holdings, balance, and total worth  
- 🧾 **Transaction History** – Keep track of all past buy/sell transactions  
- 🎨 **Responsive UI** – Simple, clean design with custom CSS  

---

## 🛠️ Tech Stack

- **Backend**: Python (Flask)  
- **Database**: SQLite (`finance.db`)  
- **Frontend**: HTML, CSS, Jinja2 templates  
- **API**: Stock price lookup (via `helpers.py` utility)  

---

## 📂 Project Structure

```
finance/
│── app.py             # Main Flask app
│── helpers.py         # Utility functions (lookup, usd, apology)
│── finance.db         # SQLite database
│── requirements.txt   # Dependencies
│── static/
│    └── styles.css    # CSS styling
│── templates/
│    ├── layout.html   # Base layout template
│    ├── index.html    # Portfolio dashboard
│    ├── register.html # User registration
│    ├── login.html    # User login
│    ├── quote.html    # Stock price lookup
│    ├── buy.html      # Buy stocks
│    ├── sell.html     # Sell stocks
│    ├── history.html  # Transaction history
│    └── apology.html  # Error messages
```

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/finance.git
   cd finance
   ```

2. **Create and activate a virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate      # Mac/Linux
   venv\Scripts\activate         # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set the Flask app environment variable**
   ```bash
   export FLASK_APP=app.py       # Mac/Linux
   set FLASK_APP=app.py          # Windows (CMD)
   ```

5. **Run the Flask app**
   ```bash
   flask run
   ```

6. **Open in browser**
   ```
   http://127.0.0.1:5000
   ```

---

## 🙌 Acknowledgements

- Built as part of **Harvard CS50x** coursework (Finance Problem Set).  
- Powered by Flask, SQLite, and Jinja2.  

---

## 📜 License

This project is for **educational purposes only**.  
Feel free to modify and extend it for personal use.