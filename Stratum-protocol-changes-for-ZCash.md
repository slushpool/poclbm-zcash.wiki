**Stratum notification:**

1. job_id
2. prevhash
3. version
4. nbits
5. ntime
6. clear_jobs

Fields removed from Zcash Stratum:
merkle_branch, coinbase1, coinbase2

**Stratum submit:**

1. worker_name - Same as in Bitcoin
2. (string) job_id - Same as in Bitcoin
3. ntime - Same as in Bitcoin
4. nonce - Same as in Bitcoin
5. soln - Equihash solution (hex-encoded data)


Fields removed from Zcash Stratum: extranonce