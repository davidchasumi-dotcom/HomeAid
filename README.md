
HomeAid is a simple Clarity smart-contract system for direct-to-citizen housing subsidy payouts. It uses two independent contracts with no cross-contract calls or trait usage.

Contracts
- subsidy-manager.clar: Manages citizen registration, eligibility flags, subsidy configuration, and payout claims.
- eligibility-verifier.clar: Records attestations that determine eligibility status per user and period. This contract is standalone and does not call the manager.

Key Concepts
- Administrator: The contract deployer (or a set admin) can configure subsidy amounts, periods, pause/unpause, and mark eligibility in the verifier.
- Citizen: Any principal that registers to participate and can later claim if eligible and not already paid for a given period.
- Periods: Integer identifiers (e.g., 1, 2, 3, ...) representing payout windows. The manager enforces a single successful claim per citizen per period.
- No Cross-Contract Calls: Each contract is self-contained by design as requested.

Data Model (subsidy-manager)
- Variables: admin, paused, subsidy-amount, current-period.
- Maps: registered-citizens, citizen-eligibility (periodic), paid-ledger (tracks claimed periods), citizen-info (optional metadata such as income level and dependents for local checks).
- Read-only views to fetch config and citizen status.

Data Model (eligibility-verifier)
- Variables: admin.
- Maps: attestations (oracle/admin marked flags per citizen and period), self-assertions (user-provided data).
- Read-only views for eligibility assessments based solely on this contract’s stored data.

Lifecycle
1) Admin deploys contracts and configures subsidy amount and period in subsidy-manager.
2) Citizens register in subsidy-manager.
3) Eligibility is recorded independently:
   - In subsidy-manager via simple local checks or admin-set flags.
   - In eligibility-verifier via attestations and/or self-assertions.
4) During an active period, registered and eligible citizens claim once. The contract transfers tokens (represented here by STX transfers) from the contract to the citizen upon successful claim.

Notes
- The example uses STX transfers for payouts. In production, you might choose a token contract and call its transfer function. To honor the "no cross-contract calls" constraint, this sample uses stx-transfer? only.
- The contracts avoid traits and external calls, focusing on core logic.

Development
- Create contracts: clarinet contract new subsidy-manager and clarinet contract new eligibility-verifier
- Check: clarinet check
- Test: add tests under tests/ and run with Clarinet/Vitest as needed.

Security Considerations
- Admin functions are restricted.
- Reentrancy is naturally limited in Clarity, but state checks prevent double-claims.
- Payouts require the contract to hold sufficient STX; fund the contract address as necessary in Devnet before claiming.

License
- MIT
