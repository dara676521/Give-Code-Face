Oluwadarasimi Idara Katriel Mesele

Cohort D

Brief: Mobile money fee calculator 

Link to live app: [https\://python-web-port-50w7.bolt.host](https://python-web-port-50w7.bolt.host)

I used Google Colab to run **main.py**.

| Test | Transfer | Python output | App output |
| :---- | :---- | :---- | :---- |
| NORMAL | 50 | Fee 0.5 total 50.5 | Fee 0.5 total 50.5 |
| BOUNDARY | 1000 | Fee 10 total 1010 | Fee 10 total 1010 |
| BOUNDARY | 2000 | Fee 40 total 2040 | Fee 40 total 2040 |
| NORMAL | 2200 | Fee 44 total 2044 | Fee 44 total 2044 |
| BAD INPUT | \-5 | Error.Invalid amount.Please enter a value within this range  | Error.Invalid amount.Please enter a value within this range  |

###  Which parts of your Python code (calculations, conditions, input checks) can you still recognise in the app, and which disappeared or changed?

I can still recognize the Core Business Logic & Calculations.The fee bands (1% for amounts $\leq 1000$ GHC and 2% for amounts $>1000$ GHC) and the total calculation (total \= amount \+ fee) translate directly into JavaScript.

 The checks to ensure the amount is at least 1 GHC (amount \< 1), doesn't exceed the balance (amount \> balance), and accounts for the fee pushing the total past the available balance (total \> balance) remain the same.

What disappeared or changed:

The input and print functions changed.They were replaced by interactive web elements—such as HTML number input fields for the balance and transfer amount, state hooks, event listeners, and a styled transaction summary card instead of text printed to a console.

### 2\. Did the app ever give a different answer from your Python? What caused it, and how did you find out?

Not really,everything was the same for me.

### 3\. What did the AI add that you didn't ask for? Was any of it wrong or unnecessary?

The AI did exactly what i told it to because my prompt was direct and clear.

### 4\. Who could actually use this app, and what would you need to change before giving it to them?

Target Audience: Mobile money users in Ghana  who want to quickly calculate transaction fees and check if their balance can cover both the transfer and the fee before executing a transaction.

What to change before release:Network Provider Tiers: Real-world mobile money systems have different fee structures depending on the network (e.g., MTN MoMo, Telecel Cash, AirtelTigo Money) or whether it's a direct-to-wallet vs. unassigned user transfer. I would need to add dropdown options for different networks.

