# A blockchain and a small cryptocurrency in Python

A working blockchain, small enough to read in one sitting, and a toy currency that runs on several connected nodes. Built while following the *Blockchain A-Z* course, which calls its currency Hadcoin.

**For learning only.** There are no wallets, signatures or security.

## Module 1: the blockchain

`Module1/blockchain.py` is a Flask server on port 5000.

- Each block stores the hash of the one before it, so changing an old block breaks the chain.
- Mining means searching for a number whose hash starts with four zeros.

| Request | What it does |
|---|---|
| `GET /mine_block` | Mines a block |
| `GET /get_chain` | Shows the whole chain |
| `GET /is_valid` | Checks that nothing has been altered |

## Module 2: the currency

Adds transactions, a reward for mining, and several nodes that agree on one chain. When nodes disagree, the longest valid chain wins.

| Request | What it does |
|---|---|
| `POST /add_transaction` | Adds a payment to the next block |
| `POST /connect_node` | Tells a node about the others |
| `GET /replace_chain` | Switches to the longest valid chain |

## Run three nodes

```bash
pip install flask requests
cd Module2
```

Start each of these in its own terminal:

```bash
python stcoin_node_5001.py
python stcoin_node_5002.py
python stcoin_node_5003.py
```

Then, using a tool such as Postman:

1. **Connect them.** Send each node the addresses of the other two. For port 5001:

   ```json
   {"nodes": ["http://127.0.0.1:5002", "http://127.0.0.1:5003"]}
   ```

2. **Add a payment** to port 5001 with `/add_transaction`:

   ```json
   {"sender": "Asha", "receiver": "Ravi", "amount": 5}
   ```

3. **Mine it** with `/mine_block` on port 5001.
4. **Sync the others** with `/replace_chain` on ports 5002 and 5003. All three now hold the same chain.

Use the three node files above. `stcoin.py` is an earlier draft with a syntax error, so it does not start.

The servers listen on every network connection, so run them only on a network you trust.
