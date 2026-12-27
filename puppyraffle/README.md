# PuppyRaffle audit (portfolio)

- `report.md`: the frozen report, tag `audit-puppyraffle-v1`
- `ReentrancyPoC.t.sol`, `FindingsPoC.t.sol`: Foundry tests that prove findings H-1 to M-3
- `hashes.txt`: the commit reviewed, the report hash and the build hash

Reproduce:

    git clone https://github.com/Cyfrin/2023-10-Puppy-Raffle && cd 2023-10-Puppy-Raffle
    git checkout 2f0f821e3cac32b010d5d60e2498ca00702210d6
    git clone https://github.com/0xpenn/audit-portfolio.git ../audit-repo
    cp ../audit-repo/puppyraffle/*.t.sol test/
    forge test --match-path test/FindingsPoC.t.sol -vv

To check the report hash, use the tag, not the working copy:

    git show audit-puppyraffle-v1:puppyraffle/report.md | sha256sum
