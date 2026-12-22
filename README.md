# Solo Miner Controller

A controller for **solo mining with your own ASIC miners**. It runs the full
network nodes on your computer, serves work to your miners over Stratum, and
switches between networks by profitability — so the miners always have
something to work on, even when one network is down.

No pool account, no third party holds your coins: a found block pays your own
address in a wallet on your own computer.

## Versions

Pick the package for your algorithm and system (Windows or Linux):

| Algorithm | Networks |
|-----------|----------|
| SHA-256   | Bitcoin (BTC), Bitcoin Cash (BCH), Bitcoin Silver (BTCS), WojakCoin (WJK), Bitcoin Cash 2 (BCH2), DigiByte (DGB) |
| scrypt    | Litecoin (LTC), DigiByte (DGB), Catcoin (CAT) — each with merged Dogecoin (DOGE) |
| BLAKE2b   | Bitcoin Knots (BTCB2), Bitcoin Knots Cash (XBTC) |

## How to start

1. Download the package for your algorithm and system from **Releases**.
2. Unpack it and run the program (Linux: `./run.sh`, Windows: double-click
   `solominercontroller.exe`).
3. Open `http://localhost:8080`. On first start you accept the license, set a
   panel password and follow the short on-screen guide.

The program downloads and installs the network nodes by itself. They are
**unmodified official releases** of each project; the program verifies the
publisher's checksum and a digitally signed list before installing, and writes
a `SOURCE.txt` next to each node so anyone can check where it came from. 

## License

See `LICENSE.txt` inside each package. The program must not be modified; the
code may contain errors, so it is provided without warranty.

## Contact

kontakt@solominercontroller.com

Website: https://solominercontroller.com
