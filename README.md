import asyncio

from web3 import AsyncWeb3
from web3.providers.persistent import WebSocketProvider

ws_url = 'wss://testnet-rpc.monad.xyz'

async def print_latest():
  async with AsyncWeb3(WebSocketProvider(ws_url)) as w3:
    subscription_id = await w3.eth.subscribe('newHeads', {})
    async for payload in w3.socket.process_subscriptions():
      print(f"New block received: {payload['result']['number']}")

if __name__ == "__main__":
  asyncio.run(print_latest())
