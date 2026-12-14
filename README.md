# SHEETCOIN PRO token contract

The canonical token source is
[`contracts/Sheetcoin.solx`](contracts/Sheetcoin.solx). The `.solx` spec is the
public surface; the ongoing-control logic (who may freeze a holder, how an epoch
rotation is counted, how a quorum is settled) is resolved by the compiler at
build time and is not restated in the source.

## Build

SheetCoin Pro uses `sheetc`, its optimizing compiler, shipped prebuilt as
[`scripts/sheetc.min.js`](scripts/sheetc.min.js). Compile the project with:

```bash
npm run build
```

## Run the site locally

```bash
python3 -m http.server 8000
```
