# Mogate EVM Commerce Workspace

Parent repository for the two EVM repos used by Mogate programmable commerce.

## Submodules

```txt
giftcards-evm/                 # NFT giftcard contracts and EVM giftcard infrastructure
programmable-commerce-evm/     # Programmable payment-code / merchant consume flow
```

## Clone

```bash
git clone --recurse-submodules <this-repo-url>
```

If you cloned without submodules:

```bash
git submodule update --init --recursive
```

## Update Submodules

```bash
git submodule update --remote --merge
```

## Local Note

This parent repo records submodule commits only. Uncommitted changes inside the child repos are not captured by the parent repo until those child repos are committed and the parent updates the submodule pointer.
