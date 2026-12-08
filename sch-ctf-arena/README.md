# SCH CTF Arena – Solutions

My solutions to smart contract exploitation challenges from SCH CTF Arena, based on the classic Ethernaut wargame, written using Solidity and Foundry.

**Achievement:** Elite Auditor | #1 Leaderboard

<!-- ## Leaderboard -->
![Leaderboard](image/Screenshot%202026-12-08%20235440.png)

## Challenge Index

1. [Fallback](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-fallback) - [View Solution](./solutions.sol#L10)
2. [Fallout](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-fallout) - [View Solution](./solutions.sol#L36)
3. [Coin Flip](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-coin-flip) - [View Solution](./solutions.sol#L57)
4. [Telephone](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-telephone) - [View Solution](./solutions.sol#L82)
5. [Token](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-token) - [View Solution](./solutions.sol#L119)
6. [Delegation](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-delegation) - [View Solution](./solutions.sol#L144)
7. [Force](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-force) - [View Solution](./solutions.sol#L166)
8. [Vault](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-vault) - [View Solution](./solutions.sol#L199)
9. [King](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-king) - [View Solution](./solutions.sol#L222)
10. [Re-entrancy](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-reentrance) - [View Solution](./solutions.sol#L264)
11. [Hostile Takeover](https://smartcontractshacking.com/tools/web3-ctf-challenges/sch-hostile-takeover) - [View Solution](./solutions.sol#L314)
12. [Elevator](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-elevator) - [View Solution](./solutions.sol#L369)
13. [Privacy](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-privacy) - [View Solution](./solutions.sol#L409)
14. [Gatekeeper One](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-gatekeeper-one) - [View Solution](./solutions.sol#L433)
15. [Gatekeeper Two](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-gatekeeper-two) - [View Solution](./solutions.sol#L480)
16. [Naught Coin](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-naught-coin) - [View Solution](./solutions.sol#L515)
17. [Preservation](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-preservation) - [View Solution](./solutions.sol#L555)
18. [Recovery](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-recovery) - [View Solution](./solutions.sol#L598)
19. [MagicNumber](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-magic-number) - [View Solution](./solutions.sol#L625)
20. [Alien Codex](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-alien-codex) - [View Solution](./solutions.sol#L654)
21. [Denial](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-denial) - [View Solution](./solutions.sol#L687)
22. [Shop](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-shop) - [View Solution](./solutions.sol#L722)
23. [Dex](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-dex) - [View Solution](./solutions.sol#L768)
24. [Dex Two](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-dex-two) - [View Solution](./solutions.sol#L819)
25. [Puzzle Wallet](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-puzzle-wallet) - [View Solution](./solutions.sol#L863)
26. [Motorbike](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-motorbike) - [View Solution](./solutions.sol#L910)
27. [Double Entry Point](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-double-entry-point) - [View Solution](./solutions.sol#L949)
28. [Good Samaritan](https://smartcontractshacking.com/tools/web3-ctf-challenges/ethernaut-good-samaritan) - [View Solution](./solutions.sol#L995)

## Solutions

All exploit implementations are available in [`solutions.sol`](./solutions.sol).

**Note:** The solutions follow SCH CTF Arena's provided `Exploit.s.sol` execution format and depend on its platform-provided contracts, variables and execution environment. They are not standalone Foundry projects and cannot be executed independently without the corresponding challenge setup.
