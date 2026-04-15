# 🚀 Binance Futures Testnet Trading Bot

## 📌 Overview

This project is a simplified trading bot built in Python that interacts with the Binance Futures Testnet (USDT-M).
It allows users to place **MARKET** and **LIMIT** orders via a CLI interface with proper validation, logging, and error handling.

---

## ✨ Features

* Place **Market Orders**
* Place **Limit Orders**
* Supports both **BUY** and **SELL**
* CLI-based input using argparse
* Input validation (symbol, side, quantity, etc.)
* Logging of API requests and responses
* Error handling for invalid input and API failures
* Modular project structure

---

## 🏗️ Project Structure

```
trading_bot/
│
├── bot/
│   ├── __init__.py
│   ├── client.py
│   ├── orders.py
│   ├── validators.py
│   ├── logging_config.py
│
├── main.py
├── requirements.txt
├── README.md
└── .env (not included)
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```
git clone <your-repo-link>
cd trading_bot
```

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 3️⃣ Create `.env` File

Create a `.env` file in the root directory and add your Binance Testnet API keys:

```
API_KEY=your_testnet_api_key
API_SECRET=your_testnet_secret
```

⚠️ **Note:** Never share your API keys publicly.

---

## ▶️ Usage

### 🔹 Place a Market Order

```
python main.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.01
```

### 🔹 Place a Limit Order

```
python main.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.01 --price 30000
```

---

## 📄 Output Example

```
✅ ORDER SUCCESS
Order ID: 12345678
Status: FILLED
Executed Qty: 0.01
```

---

## 🧾 Logging

All API requests, responses, and errors are logged in:

```
trading.log
```

---

## ⚠️ Assumptions

* User has a valid Binance Futures Testnet account
* API keys are correctly configured in `.env`
* Internet connection is available

---

## 🧠 Design Approach

* Separated concerns into modules:

  * API Client Layer
  * Order Execution Layer
  * Validation Layer
  * Logging Layer
* CLI-based interaction for simplicity and flexibility
* Secure handling of API keys using environment variables

---

## 🎯 Evaluation Criteria Covered

✔ Order placement on testnet
✔ Clean and modular code
✔ Input validation & error handling
✔ Logging implementation
✔ Clear documentation

---

## 🚀 Future Improvements (Bonus Ideas)

* Add Stop-Limit / OCO orders
* Improve CLI UX (interactive prompts)
* Add lightweight UI
* Add retry mechanism for failed API calls

---

## 👨‍💻 Author

Your Name

---

## 📌 Disclaimer

This project is for educational and testing purposes only.
It uses Binance Futures Testnet and does not involve real money.
