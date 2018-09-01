# Functionality

Overview of the functionality of Dexm

### Wallet

Create a wallet

```sh
$ ./dexm mw [filename]
$ ./dexm mw myWallet
INFO[0000] Generated wallet DexmwEY1q3adpWHpPVx1cx4e7YDMSaWl634a5be
```
- [filename] : Name of the file where it will save your wallet


Create a vanity wallet

```sh
$ ./dexm mvw [filename] [regex]  [cores]
```
- [filename] : Name of the file where it will save your wallet
- [regex] : A sequence of continuous letter (Base58 encoding) that your wallet address will contain
- [cores] : The number of cores you want to use to find the vanity

Example
```sh
$ ./dexm mvw myWallet God 100
INFO[0020] Found wallet: DexmGod4Vkp6mf3ZgXZDhnVY7ATnpCBl212aa72e
```