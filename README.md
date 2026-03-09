# base6iimport time
from web3 import Web3

RPC_URL = "https://mainnet.base.org"
INTERVAL = 5  # seconds


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Tracking gas price...\n")

    last_gas = None

    while True:
        try:
            gas_price = w3.eth.gas_price
            gas_gwei = w3.from_wei(gas_price, "gwei")

            if last_gas is None:
                print(f"Current gas: {gas_gwei} Gwei")
            else:
                if gas_price != last_gas:
                    change = gas_price - last_gas
                    change_gwei = w3.from_wei(change, "gwei")

                    print(f"Gas: {gas_gwei} Gwei | Change: {change_gwei}")

            last_gas = gas_price

            time.sleep(INTERVAL)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
