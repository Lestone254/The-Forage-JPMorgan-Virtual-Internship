# JPMorgan Chase Software Engineering Virtual Experience (Forage)

My work for Task 1 of the JPMorgan Chase & Co. software engineering virtual experience on [Forage](https://www.theforage.com/): interfacing with a stock price data feed.

## What it does

- `server3.py` simulates a stock exchange: it replays the order book in `test.csv` and serves top-of-book quotes over HTTP on port 8080.
- `client3.py` polls the server and, for each stock, works out the **price** as the mid-point of the top bid and ask, then the **ratio** between the prices of stocks ABC and DEF.
- `client_test.py` holds unit tests for those calculations.

## Run it

Everything is in `jpMorgan/jpMorgan/`. Use Python 3:

```bash
cd jpMorgan/jpMorgan
pip install -r requirements.txt
python server3.py      # terminal 1
python client3.py      # terminal 2
python -m unittest client_test.py
```
