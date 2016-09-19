**Stratum notification:**

1. job_id - Same as in Bitcoin
2. prevhash - Same as in Bitcoin
3. version - Same as in Bitcoin
4. merkle_root - hex-encoded merkle root pre-computed by server
5. nbits - Same as in Bitcoin
6. ntime - Same as in Bitcoin
7. clear_jobs

Fields removed from Zcash Stratum:
merkle_branch, coinbase1, coinbase2

**Stratum submit:**

1. worker_name - Same as in Bitcoin
2. (string) job_id - Same as in Bitcoin
3. ntime - Same as in Bitcoin
4. nonce - Same as in Bitcoin
5. soln - Equihash solution (hex-encoded data)


Fields removed from Zcash Stratum: extranonce