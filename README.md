<<<<<<< HEAD
# 🌈 MoodDiary — Decentralized Mood Diary DApp

MoodDiary is a simple decentralized application (DApp) built on the Ethereum blockchain. It allows users to connect their MetaMask wallet, store a mood/message on a Solidity smart contract, and retrieve the stored mood directly from the blockchain.

The project is deployed and tested on the **Sepolia Ethereum Testnet**.

---

## 🚀 Live Project

**Live Demo:**
Add your deployed GitHub Pages / Netlify URL here.

**GitHub Repository:**
Add your GitHub repository URL here.

---

## 📌 Features

* 🔗 Connect MetaMask wallet
* ⛓️ Interact with an Ethereum smart contract
* 📝 Set/store a mood on the blockchain
* 🔍 Read the stored mood from the blockchain
* 🌐 Sepolia Testnet support
* ⚡ Fast blockchain interaction using Viem
* 💻 Simple and responsive user interface
* 🔐 Wallet-based authentication through MetaMask

---

## 🛠️ Tech Stack

| Technology   | Purpose                                   |
| ------------ | ----------------------------------------- |
| Solidity     | Smart contract development                |
| Ethereum     | Blockchain network                        |
| Sepolia      | Ethereum test network                     |
| JavaScript   | Frontend logic                            |
| HTML5        | User interface                            |
| CSS3         | Styling and design                        |
| Viem         | Ethereum blockchain interaction           |
| MetaMask     | Wallet connection                         |
| Remix IDE    | Smart contract development and deployment |
| Git & GitHub | Version control and project hosting       |

---

## 📂 Project Structure

```text
MoodDiary-dApp/
│
├── index.html
├── style.css
├── script.js
│
├── contracts/
│   └── MoodDiary.sol
│
├── abi/
│   └── MoodDiaryABI.json
│
├── README.md
│
└── .gitignore
```

---

## ⚙️ Smart Contract

The MoodDiary smart contract is written in Solidity.

### Contract Functions

#### `setMood(string _mood)`

Stores a mood/message on the blockchain.

Example:

```solidity
setMood("hello dev");
```

#### `getMood()`

Returns the currently stored mood/message.

Example:

```solidity
getMood();
```

---

## 📜 Smart Contract Code

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract MoodDiary {
    string public mood;

    function setMood(string memory _mood) public {
        mood = _mood;
    }

    function getMood() public view returns (string memory) {
        return mood;
    }
}
```

---

## 🌐 Network Information

This project is designed to work with the Ethereum Sepolia Testnet.

```text
Network: Ethereum Sepolia
Chain ID: 11155111
Currency: SepoliaETH
```

> Make sure MetaMask is connected to the Sepolia Testnet before interacting with the smart contract.

---

## 📍 Smart Contract Address

```text
0xCDE49dE1FEe4499cABD75623e28c83D7B4BDa2aA
```

### Network

```text
Sepolia Testnet
```

> Make sure this address matches the contract deployed on your Sepolia network.

---

## 🔐 MetaMask Setup

To use the DApp:

1. Install the MetaMask browser extension.
2. Create or import a wallet.
3. Enable/select the **Sepolia Test Network**.
4. Make sure your wallet has some **SepoliaETH**.
5. Open the MoodDiary DApp.
6. Click **Connect Wallet**.
7. Approve the connection request in MetaMask.
8. Enter a mood/message.
9. Click the button to store it on the blockchain.
10. Confirm the transaction in MetaMask.
11. Use the read function to retrieve the stored mood.

---

## 💰 Getting SepoliaETH

The DApp runs on the Sepolia Testnet, so you need SepoliaETH for transaction gas fees.

SepoliaETH is testnet ETH and does not represent real Ethereum value.

You can obtain test ETH from an Ethereum Sepolia faucet.

---

## 🧑‍💻 Run the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/MoodDiary-dApp.git
```

### 2. Open the project

```bash
cd MoodDiary-dApp
```

### 3. Run the frontend

If the project is a simple HTML/CSS/JavaScript project, you can open `index.html` using a local development server.

For example, using VS Code:

1. Install the **Live Server** extension.
2. Right-click `index.html`.
3. Select **Open with Live Server**.

The application will open in your browser.

---

## 🔗 How the DApp Works

The basic architecture of the application is:

```text
                    ┌──────────────────┐
                    │      User        │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │   MoodDiary UI   │
                    │ HTML/CSS/JS       │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │     Viem         │
                    │ Blockchain API   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │    MetaMask      │
                    │      Wallet      │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Ethereum Sepolia │
                    │    Testnet       │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │  MoodDiary       │
                    │ Smart Contract   │
                    └──────────────────┘
```

---

## 🔄 Application Flow

### Write Mood

```text
User enters mood
       ↓
Frontend calls setMood()
       ↓
Viem creates transaction
       ↓
MetaMask asks for confirmation
       ↓
User confirms transaction
       ↓
Sepolia processes transaction
       ↓
Mood is stored on blockchain
```

### Read Mood

```text
User requests mood
       ↓
Frontend calls getMood()
       ↓
Viem reads smart contract
       ↓
Blockchain returns stored mood
       ↓
Frontend displays mood
```

---

## 🔒 Security

This project is intended for educational and demonstration purposes.

### Never commit the following to GitHub:

```text
Private keys
Seed phrases
Wallet passwords
API keys
Secret tokens
Environment secrets
```

If sensitive credentials are required, use environment variables and add `.env` to `.gitignore`.

Example:

```text
.env
.env.local
node_modules/
dist/
```

---

## 🧪 Testing

The smart contract can be tested using:

* Remix IDE
* MetaMask
* Ethereum Sepolia Testnet

Before testing transactions, verify:

```text
MetaMask Network → Sepolia
Chain ID → 11155111
Contract Address → Correct Sepolia address
```

---

## 🐛 Common Issues

### Chain ID mismatch

If you see:

```text
Current Chain ID: 1
Expected Chain ID: 11155111
```

your wallet is connected to Ethereum Mainnet while the application expects Sepolia.

**Solution:** Switch MetaMask to the Sepolia Testnet.

---

### `getMood()` returns no data

If you see:

```text
The contract function "getMood" returned no data
```

check:

* Contract address
* Selected network
* ABI
* Smart contract deployment
* MetaMask network

The frontend contract address must match the contract deployed on Sepolia.

---

### Transaction fails

Check that:

* MetaMask is connected.
* Sepolia is selected.
* Your wallet has enough SepoliaETH.
* The contract address is correct.
* The ABI matches the deployed contract.

---

## 🎯 Future Improvements

The project can be extended with:

* 👤 User-specific mood history
* 📅 Mood timeline
* 📊 Mood analytics
* 🎨 Better UI/UX
* 🌙 Dark/Light theme
* 📱 Mobile responsive design
* 🖼️ IPFS integration
* 🔐 User authentication
* 📈 Mood visualization
* 🧾 Transaction history
* 🔔 Blockchain event notifications

---

## 📚 Learning Objectives

This project demonstrates practical concepts of:

* Blockchain fundamentals
* Smart contract development
* Solidity
* Ethereum transactions
* Testnet deployment
* MetaMask wallet integration
* Viem
* Web3 frontend development
* Smart contract read/write operations
* Git and GitHub

---

## 👨‍💻 Author

**Rohit**

B.Tech CSE (AI) & Blockchain Developer

---

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub.

---

## 📄 License

This project is licensed under the MIT License.
=======
# MoodChain-Decentralized-Mood-Diary-dApp
A decentralized mood diary that enables users to store and retrieve mood records on-chain using Ethereum smart contracts.
>>>>>>> 4f309fd2144c00b74298f484b97ffc45b41f0d95
>>>>>>> Thankyou
