# clone-lin-spark-ssr-oracle

Experimental **LIN** clone of Spark/Sky `SSROracleBase`
`getAPR` / `getConversionRateLinearApprox` / `getConversionRateBinomialApprox` (uint64-scale).
Day-scale YEAR'=365; RAY'=1e9. Exact `_rpow` Yul conversion is rejected.

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [sky-ecosystem/xchain-ssr-oracle](https://github.com/sky-ecosystem/xchain-ssr-oracle) `4a23d1f826e32b0bf92a71436dd00ec8dfadef59`
  - `src/SSROracleBase.sol` sha256 `fba9c49fca4807ce040a746312616010fbf3642bcb15a11cd9cd836df5ec95c1` blob `e09dbab3b073bc36dc56185bf2d9848c05bfd601`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_spark_ssr_oracle.lin`](src/lin_spark_ssr_oracle.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/spark_ssr_oracle_c11.c`](test/oracles/spark_ssr_oracle_c11.c)
- **Transpilable kernel:** [`test/oracles/spark_ssr_oracle_kernel.c`](test/oracles/spark_ssr_oracle_kernel.c)
- **Proofs (lin-open only):** `examples/spark_ssr_oracle/` and `make spark-ssr-oracle-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production oracle.

Named goldens (uint64-scale, `RAY'=1e9`, `YEAR'=365`):

| id | inputs | result |
|---|---|---|
| 5% day-scale getAPR | ssr=1000136986 | **49999890** |
| 1y linear chi | chi=1.0 | **1049999890** |
| 1y binomial chi | chi=1.0 | **1051195630** |
| 10d linear / binomial | chi=1.0 | **1001369860** / **1001370670** |
| timestamp == rho | | **chi (identity)** |
| timestamp < rho | | **ok=0** |

ssr / chi / rho / timestamp are arguments
(Yul `_rpow`, 1e27 RAY, `365 days`, unchecked wrap, packed uint96/120/40 not executed).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from Spark PSM3 quotes, UsdcVault convert, and Maker pot.drip/rpow.

## Reproduce proofs (in lin-open)

```
make spark-ssr-oracle-proof
```

## Not claimed

Yul `_rpow` / 1e27 RAY / `365 days` / unchecked wrap / packed `SUSDSData` / `block.timestamp`.
LIN replacing Spark, Sky, or the EVM. TVL or dollar savings. zk soundness.
Hidden oracle SLOADs.
