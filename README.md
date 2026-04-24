# base123bimport time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

WINDOW_BLOCKS = 20
FLOW_THRESHOLD = 10  # total interactions (in + out)


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Tracking high-flow wallets...\n")

    last_block = w3.eth.block_number

    while True:
        try:
            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                from_block = current_block - WINDOW_BLOCKS
                to_block = current_block

                flow_counter = defaultdict(int)

                for b in range(from_block, to_block + 1):

                    block = w3.eth.get_block(b, full_transactions=True)

                    for tx in block.transactions:

                        sender = tx["from"]
                        receiver = tx["to"]

                        flow_counter[sender] += 1

                        if receiver:
                            flow_counter[receiver] += 1

                print(f"\nBlocks {from_block} → {to_block}")

                for wallet, count in flow_counter.items():
                    if count >= FLOW_THRESHOLD:
                        print("🔄 High Flow Wallet")
                        print("Wallet:", wallet)
                        print("Interactions:", count)
                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
