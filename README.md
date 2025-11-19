# Food Order

## Project Description
The Food Order contract provides a simple system for placing and tracking food orders on the Stellar blockchain. It allows customers to place orders with unique order IDs and store the items they wish to order. This creates an immutable record of orders that can be verified on-chain. The contract enables transparent order tracking for restaurants and food delivery services while keeping implementation simple and cost-effective.

This contract revolutionizes how food orders are tracked and managed. By storing orders on the blockchain, restaurants and delivery services can maintain a permanent, verifiable record of all orders. Customers can verify their order details, and businesses can demonstrate transparency in their operations. This is perfect for restaurants, food delivery platforms, meal kit services, or any food-related business that wants to provide transparent order tracking to customers.

**Key Benefits:**
- **Immutable Records**: Order history is permanently stored and cannot be altered
- **Transparency**: Customers can verify their order details on the blockchain
- **Accountability**: Restaurants can demonstrate transparent order management
- **Dispute Resolution**: Permanent records help resolve order disputes
- **Analytics**: Complete order history available for business analytics
- **Cost-Effective**: Low-cost solution for order tracking

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CCZ3OHNRT6PMAIZRY5KOX4IUXKQ26LBNFTEZQK3PZR3OCL2L7VQTKGN5`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CCZ3OHNRT6PMAIZRY5KOX4IUXKQ26LBNFTEZQK3PZR3OCL2L7VQTKGN5](https://stellar.expert/explorer/testnet/contract/CCZ3OHNRT6PMAIZRY5KOX4IUXKQ26LBNFTEZQK3PZR3OCL2L7VQTKGN5)

## Features
- Simple getter function to retrieve order details
- Simple setter function to place orders
- Basic storage model using order ID to items mapping
- Minimal, gas-efficient logic

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-15.wasm \
  --source-account alice \
  --network testnet \
  --alias project-15
```


