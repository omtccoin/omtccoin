# OMTC² | Open-Matrix-Tensor-Compute-Coin

**The proof-of-work coin for NVIDIA Tensor Core GPUs.** Launch planned for Q1 2027.

[Website](https://omtccoin.com) · [Discord](https://discord.gg/nSAmrjwQUz) · [X](https://x.com/OMTCcoin)

## Mining

- **Made for Tensor Cores:** NVIDIA GPUs from 2018 on. H100, H200 and B200 in data centers, RTX 20 and newer at home. 2 GB of free GPU memory are enough.
- **Makes room for other work:** the miner can wait until the GPU is idle, and it stops by itself when another program needs the GPU.
- **Solo or pool:** the software for running a pool is included.
- **From one GPU to a data center:** one dashboard for all GPUs of a computer, and one command that turns a Linux machine into a miner.

## Payments

- **Two signatures on every payment:** Ed25519 and ML-DSA-87 (NIST standard FIPS 204), built to resist quantum computers.
- **Work orders:** coins stay locked on the chain until the person both sides chose releases all of them, a part or nothing. No commission.
- **Shared wallets:** up to 15 people hold one address together, with a rule such as 2 of 3 signatures.
- **Spare key:** if a key is stolen, the spare key replaces it, and the address stays the same.

## AI and developers

- **AI plug-in (MCP):** an AI assistant can check the node, run the miners and pay up to a daily limit. Everything is off by default.
- **Developer interface:** JSON-RPC as in Bitcoin's node, and JSON output from every wallet command.
- **Purses for bots:** a program gets its own small wallet and can spend nothing beyond it.
- **Running tabs:** thousands of small payments between two programs, with only two entries on the chain.
- **Paid web requests:** programs pay for web content by themselves, with the open standard x402.
- **Paid AI answers:** a model on your GPU answers paid questions, and your own AI program can buy such answers.
- **File sales:** the buyer receives the key at the moment the seller receives the coins.

## Network and security

- **No presale, no premine, no developer fee:** nobody holds coins before the launch.
- **Encrypted connections between nodes:** BIP 324 with ML-KEM-1024 (NIST standard FIPS 203).
- **Full verification:** every node checks every block itself.
- **Wallet with a graphical window and a block explorer,** for Linux and Windows.

## Source code

The source code will be published here with the first release, under the BSD licence.

OMTC² is new software. Nobody outside the project has reviewed the mining algorithm yet. Use it at your own risk.
