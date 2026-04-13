# PayTrust - Smart Contract Issues

## Contract Architecture Overview

PayTrust consists of 4 main contracts:
- **Reputation Contract**: Manages on-chain reputation scores and attestations
- **Payroll Contract**: Dynamic salary streaming based on reputation multipliers
- **Governance Contract**: Reputation-weighted voting and slashing mechanisms
- **Treasury Contract**: Multi-sig vault with reputation-based access control

---

## Reputation Contract Issues (Issues 1-30)

### SC-REP-001: Initialize reputation contract
Implement the `initialize` function that sets up the contract admin and initial configuration parameters including base reputation score, max reputation cap, and decay rate.

**Labels**: `smart-contract`, `reputation`, `initialization`, `good-first-issue`

---

### SC-REP-002: Create reputation profile for new user
Implement `create_profile` function that initializes a new user's reputation profile with default score of 100. Should emit a `profile_created` event.

**Labels**: `smart-contract`, `reputation`, `core`

---

### SC-REP-003: Add reputation attestation from verified attester
Implement `add_attestation` function allowing verified attesters to vouch for a user's reputation. Should include attester weight, category, and optional comment.

**Labels**: `smart-contract`, `reputation`, `attestation`

---

### SC-REP-004: Calculate weighted reputation score
Implement the reputation calculation algorithm that aggregates attestations, GitHub activity, and DAO participation scores with configurable weights.

**Labels**: `smart-contract`, `reputation`, `algorithm`

---

### SC-REP-005: Decay reputation over time
Implement time-based reputation decay where scores decrease by a configurable percentage per epoch if no new attestations are received.

**Labels**: `smart-contract`, `reputation`, `decay`

---

### SC-REP-006: Slash reputation via governance proposal
Implement `slash_reputation` function callable only by governance contract that reduces a user's reputation based on misconduct proposals.

**Labels**: `smart-contract`, `reputation`, `governance-integration`

---

### SC-REP-007: Delegate reputation to another address
Implement `delegate_reputation` allowing users to delegate their reputation voting power to a trusted delegate.

**Labels**: `smart-contract`, `reputation`, `delegation`

---

### SC-REP-008: Revoke delegation
Implement `revoke_delegation` allowing delegators to reclaim their delegated reputation.

**Labels**: `smart-contract`, `reputation`, `delegation`

---

### SC-REP-009: Add GitHub activity verification
Implement integration with oracle to verify GitHub commits, PRs, and code reviews. Each verified activity adds reputation points.

**Labels**: `smart-contract`, `reputation`, `oracle`, `external-integration`

---

### SC-REP-010: Add DAO participation scoring
Implement function to track and score DAO voting participation, proposal creation, and successful proposal execution.

**Labels**: `smart-contract`, `reputation`, `governance-integration`

---

### SC-REP-011: Set attester verification status
Implement `set_attester_status` allowing admin to mark addresses as verified attesters with associated weight.

**Labels**: `smart-contract`, `reputation`, `admin`

---

### SC-REP-012: Remove attester verification
Implement `remove_attester` to revoke attester privileges when needed.

**Labels**: `smart-contract`, `reputation`, `admin`

---

### SC-REP-013: Query user reputation score
Implement `get_reputation` view function returning current score, breakdown by category, and last update timestamp.

**Labels**: `smart-contract`, `reputation`, `query`

---

### SC-REP-014: Query user's attestations
Implement `get_attestations` returning all attestations received by a user with attester info and timestamps.

**Labels**: `smart-contract`, `reputation`, `query`

---

### SC-REP-015: Get reputation leaderboard
Implement `get_leaderboard` returning top N users by reputation score with pagination.

**Labels**: `smart-contract`, `reputation`, `query`

---

### SC-REP-016: Set reputation category weights
Implement `set_category_weights` allowing admin to configure weight distribution across reputation sources (GitHub, attestations, DAO).

**Labels**: `smart-contract`, `reputation`, `configuration`

---

### SC-REP-017: Set decay parameters
Implement `set_decay_config` to configure decay rate, decay interval, and minimum floor reputation.

**Labels**: `smart-contract`, `reputation`, `configuration`

---

### SC-REP-018: Apply decay to all profiles
Implement batch decay function that reduces reputation for all profiles based on elapsed time since last decay epoch.

**Labels**: `smart-contract`, `reputation`, `batch-operation`

---

### SC-REP-019: Export reputation data
Implement `export_reputation` for integration with other contracts, returning structured reputation data.

**Labels**: `smart-contract`, `reputation`, `integration`

---

### SC-REP-020: Validate attestation uniqueness
Add validation to prevent duplicate attestations from same attester to same user within cooldown period.

**Labels**: `smart-contract`, `reputation`, `validation`

---

### SC-REP-021: Set max reputation cap
Implement `set_max_reputation` allowing admin to configure maximum attainable reputation score.

**Labels**: `smart-contract`, `reputation`, `configuration`

---

### SC-REP-022: Add reputation transfer restrictions
Implement validation preventing reputation from being transferred between addresses (non-transferrable design).

**Labels**: `smart-contract`, `reputation`, `validation`

---

### SC-REP-023: Emit attestation events
Ensure all attestation operations emit proper events with attester, target, score delta, and category.

**Labels**: `smart-contract`, `reputation`, `events`

---

### SC-REP-024: Add attestation cooldown
Implement cooldown period between attestations from same attester to same target.

**Labels**: `smart-contract`, `reputation`, `rate-limiting`

---

### SC-REP-025: Implement attestation categories
Add support for different attestation categories: technical, collaboration, leadership, community.

**Labels**: `smart-contract`, `reputation`, `categories`

---

### SC-REP-026: Add reputation history tracking
Implement storage for reputation change history with reason codes.

**Labels**: `smart-contract`, `reputation`, `history`

---

### SC-REP-027: Calculate reputation percentile
Implement function to calculate user's reputation percentile rank among all profiles.

**Labels**: `smart-contract`, `reputation`, `analytics`

---

### SC-REP-028: Set minimum reputation for payroll eligibility
Implement threshold check for payroll participation based on minimum reputation score.

**Labels**: `smart-contract`, `reputation`, `eligibility`

---

### SC-REP-029: Add bulk attestation import
Implement admin function to import attestations from external reputation systems during migration.

**Labels**: `smart-contract`, `reputation`, `migration`

---

### SC-REP-030: Upgrade reputation contract WASM
Implement upgradeable contract pattern allowing admin to update contract logic.

**Labels**: `smart-contract`, `reputation`, `upgrade`

---

## Payroll Contract Issues (Issues 31-60)

### SC-PAY-031: Initialize payroll contract
Implement `initialize` setting up admin, treasury address, and reputation contract reference.

**Labels**: `smart-contract`, `payroll`, `initialization`

---

### SC-PAY-032: Create reputation-weighted salary stream
Implement `create_stream` that calculates base salary × reputation multiplier for dynamic compensation.

**Labels**: `smart-contract`, `payroll`, `streaming`

---

### SC-PAY-033: Calculate reputation multiplier
Implement multiplier calculation: users with reputation 100-200 get 1.0x, 200-300 get 1.2x, 300-400 get 1.5x, 400+ get 2.0x.

**Labels**: `smart-contract`, `payroll`, `calculation`

---

### SC-PAY-034: Claim accrued salary tokens
Implement `claim` allowing employees to withdraw accrued tokens based on elapsed time and current reputation.

**Labels**: `smart-contract`, `payroll`, `claim`

---

### SC-PAY-035: Update stream based on reputation change
Implement `update_stream` that adjusts payout rate when employee's reputation score changes.

**Labels**: `smart-contract`, `payroll`, `dynamic`

---

### SC-PAY-036: Pause stream on reputation drop
Implement automatic stream pausing when reputation falls below minimum threshold.

**Labels**: `smart-contract`, `payroll`, `automation`

---

### SC-PAY-037: Resume stream after reputation recovery
Implement `resume_stream` allowing reactivation once reputation recovers above threshold.

**Labels**: `smart-contract`, `payroll`, `recovery`

---

### SC-PAY-038: Cancel stream and refund unstreamed
Implement `cancel_stream` returning unstreamed tokens to treasury after settling claimable amount.

**Labels**: `smart-contract`, `payroll`, `cancellation`

---

### SC-PAY-039: Set base salary for employee
Implement `set_base_salary` allowing admin to configure employee's base salary before multiplier.

**Labels**: `smart-contract`, `payroll`, `configuration`

---

### SC-PAY-040: Set multiplier brackets
Implement `set_multiplier_brackets` configuring reputation ranges and corresponding multipliers.

**Labels**: `smart-contract`, `payroll`, `configuration`

---

### SC-PAY-041: Add employee to payroll
Implement `add_employee` registering a new employee with wallet address and base salary.

**Labels**: `smart-contract`, `payroll`, `employee-management`

---

### SC-PAY-042: Remove employee from payroll
Implement `remove_employee` cancelling all streams and settling final payment.

**Labels**: `smart-contract`, `payroll`, `employee-management`

---

### SC-PAY-043: Get stream details
Implement `get_stream` returning current stream status, rate, claimed amount, and reputation multiplier.

**Labels**: `smart-contract`, `payroll`, `query`

---

### SC-PAY-044: Get claimable amount
Implement `get_claimable` calculating tokens available for claim at current timestamp.

**Labels**: `smart-contract`, `payroll`, `query`

---

### SC-PAY-045: Get employee payroll summary
Implement `get_employee_summary` returning total streams, total claimed, and current salary.

**Labels**: `smart-contract`, `payroll`, `query`

---

### SC-PAY-046: Fund payroll contract
Implement `fund` allowing treasury to deposit tokens for payroll distribution.

**Labels**: `smart-contract`, `payroll`, `funding`

---

### SC-PAY-047: Get payroll contract balance
Implement `get_balance` returning total tokens available for distribution.

**Labels**: `smart-contract`, `payroll`, `query`

---

### SC-PAY-048: Set minimum reputation threshold
Implement `set_min_reputation` configuring minimum reputation required for payroll eligibility.

**Labels**: `smart-contract`, `payroll`, `configuration`

---

### SC-PAY-049: Handle token transfer on claim
Implement actual token transfer when claim is executed (currently marked TODO).

**Labels**: `smart-contract`, `payroll`, `token-integration`

---

### SC-PAY-050: Handle token transfer on stream creation
Implement escrow of total stream amount from treasury on stream creation.

**Labels**: `smart-contract`, `payroll`, `token-integration`

---

### SC-PAY-051: Emit stream creation events
Emit events with employee, base salary, multiplier, and stream parameters.

**Labels**: `smart-contract`, `payroll`, `events`

---

### SC-PAY-052: Emit claim events
Emit events with employee, amount claimed, and timestamp.

**Labels**: `smart-contract`, `payroll`, `events`

---

### SC-PAY-053: Add stream pause functionality
Implement manual pause allowing admin to temporarily stop a stream.

**Labels**: `smart-contract`, `payroll`, `pause`

---

### SC-PAY-054: Add stream resume functionality
Implement manual resume to reactivate a paused stream.

**Labels**: `smart-contract`, `payroll`, `resume`

---

### SC-PAY-055: Calculate stream duration extension
Implement logic to extend stream end time when paused to preserve total payout.

**Labels**: `smart-contract`, `payroll`, `calculation`

---

### SC-PAY-056: Add batch claim functionality
Implement batch claim allowing employees to claim from multiple streams in one transaction.

**Labels**: `smart-contract`, `payroll`, `batch`

---

### SC-PAY-057: Validate stream creation parameters
Add validation for start time < end time, valid token address, positive amount.

**Labels**: `smart-contract`, `payroll`, `validation`

---

### SC-PAY-058: Set max salary cap
Implement maximum salary cap to prevent excessive payouts even at max reputation.

**Labels**: `smart-contract`, `payroll`, `limits`

---

### SC-PAY-059: Add payroll schedule configuration
Implement configurable payroll periods (weekly, bi-weekly, monthly).

**Labels**: `smart-contract`, `payroll`, `scheduling`

---

### SC-PAY-060: Upgrade payroll contract WASM
Implement upgradeable contract pattern for payroll contract.

**Labels**: `smart-contract`, `payroll`, `upgrade`

---

## Governance Contract Issues (Issues 61-85)

### SC-GOV-061: Initialize governance contract
Implement `initialize` setting up admin, reputation contract reference, and voting parameters.

**Labels**: `smart-contract`, `governance`, `initialization`

---

### SC-GOV-062: Create reputation slashing proposal
Implement `propose_slash` allowing members to propose reputation reduction for misconduct.

**Labels**: `smart-contract`, `governance`, `proposals`

---

### SC-GOV-063: Vote on slashing proposal with reputation weight
Implement voting where each member's vote weight equals their reputation score.

**Labels**: `smart-contract`, `governance`, `voting`

---

### SC-GOV-064: Finalize slashing proposal
Implement `finalize` checking quorum and executing reputation reduction if passed.

**Labels**: `smart-contract`, `governance`, `execution`

---

### SC-GOV-065: Create attester promotion proposal
Implement proposal to promote users to verified attester status via governance.

**Labels**: `smart-contract`, `governance`, `proposals`

---

### SC-GOV-066: Create attester demotion proposal
Implement proposal to remove attester privileges via governance vote.

**Labels**: `smart-contract`, `governance`, `proposals`

---

### SC-GOV-067: Set quorum threshold
Implement `set_quorum` configuring minimum reputation weight required for proposal passage.

**Labels**: `smart-contract`, `governance`, `configuration`

---

### SC-GOV-068: Set voting duration
Implement `set_voting_duration` configuring how long proposals remain active.

**Labels**: `smart-contract`, `governance`, `configuration`

---

### SC-GOV-069: Set execution delay
Implement delay between proposal passage and execution for security.

**Labels**: `smart-contract`, `governance`, `configuration`

---

### SC-GOV-070: Query proposal status
Implement `get_proposal` returning full proposal details and current vote counts.

**Labels**: `smart-contract`, `governance`, `query`

---

### SC-GOV-071: Query member's vote
Implement `get_vote` showing how a specific member voted on a proposal.

**Labels**: `smart-contract`, `governance`, `query`

---

### SC-GOV-072: Get active proposals
Implement `get_active_proposals` returning all proposals currently accepting votes.

**Labels**: `smart-contract`, `governance`, `query`

---

### SC-GOV-073: Cancel proposal
Implement `cancel_proposal` allowing proposer to withdraw before voting starts.

**Labels**: `smart-contract`, `governance`, `cancellation`

---

### SC-GOV-074: Add proposal type categories
Implement support for different proposal types: slashing, attester, configuration, treasury.

**Labels**: `smart-contract`, `governance`, `types`

---

### SC-GOV-075: Validate proposal creation
Add validation ensuring proposer has minimum reputation to submit proposals.

**Labels**: `smart-contract`, `governance`, `validation`

---

### SC-GOV-076: Prevent double voting
Add check to prevent same address from voting multiple times on same proposal.

**Labels**: `smart-contract`, `governance`, `validation`

---

### SC-GOV-077: Emit proposal events
Emit events for proposal creation, voting, and execution.

**Labels**: `smart-contract`, `governance`, `events`

---

### SC-GOV-078: Add abstain vote option
Implement abstain voting that counts toward quorum but not toward passage.

**Labels**: `smart-contract`, `governance`, `voting`

---

### SC-GOV-079: Calculate voting power from delegated reputation
Implement calculation of voting power including delegated reputation.

**Labels**: `smart-contract`, `governance`, `delegation`

---

### SC-GOV-080: Set minimum reputation for proposal creation
Implement minimum reputation threshold for submitting governance proposals.

**Labels**: `smart-contract`, `governance`, `thresholds`

---

### SC-GOV-081: Set slashing amount range
Implement min/max slashing amounts that can be proposed.

**Labels**: `smart-contract`, `governance`, `limits`

---

### SC-GOV-082: Add emergency pause for governance
Implement emergency pause functionality for security incidents.

**Labels**: `smart-contract`, `governance`, `security`

---

### SC-GOV-083: Create payroll configuration proposal
Implement proposal type for changing payroll multiplier brackets via governance.

**Labels**: `smart-contract`, `governance`, `proposals`

---

### SC-GOV-084: Add proposal execution queue
Implement queue system for executing multiple passed proposals in order.

**Labels**: `smart-contract`, `governance`, `execution`

---

### SC-GOV-085: Upgrade governance contract WASM
Implement upgradeable contract pattern for governance contract.

**Labels**: `smart-contract`, `governance`, `upgrade`

---

## Treasury Contract Issues (Issues 86-100)

### SC-TR-086: Initialize treasury contract
Implement `initialize` setting up multi-sig signers, threshold, and connected contracts.

**Labels**: `smart-contract`, `treasury`, `initialization`

---

### SC-TR-087: Propose withdrawal
Implement `propose_withdrawal` creating pending withdrawal request requiring approvals.

**Labels**: `smart-contract`, `treasury`, `withdrawal`

---

### SC-TR-088: Approve withdrawal
Implement `approve_withdrawal` adding signer approval to pending withdrawal.

**Labels**: `smart-contract`, `treasury`, `approval`

---

### SC-TR-089: Execute withdrawal after threshold
Implement automatic execution when approval threshold is reached.

**Labels**: `smart-contract`, `treasury`, `execution`

---

### SC-TR-090: Cancel withdrawal proposal
Implement `cancel_withdrawal` allowing proposer to cancel pending request.

**Labels**: `smart-contract`, `treasury`, `cancellation`

---

### SC-TR-091: Add signer
Implement `add_signer` allowing admin to add new authorized signers.

**Labels**: `smart-contract`, `treasury`, `signer-management`

---

### SC-TR-092: Remove signer
Implement `remove_signer` revoking signer authorization.

**Labels**: `smart-contract`, `treasury`, `signer-management`

---

### SC-TR-093: Set approval threshold
Implement `set_threshold` changing number of approvals required.

**Labels**: `smart-contract`, `treasury`, `configuration`

---

### SC-TR-094: Fund treasury
Implement `fund` allowing deposits to treasury with proper event emission.

**Labels**: `smart-contract`, `treasury`, `funding`

---

### SC-TR-095: Get treasury balance
Implement `get_balance` returning current treasury token balance.

**Labels**: `smart-contract`, `treasury`, `query`

---

### SC-TR-096: Get pending withdrawals
Implement `get_pending_withdrawals` returning all active withdrawal requests.

**Labels**: `smart-contract`, `treasury`, `query`

---

### SC-TR-097: Add reputation-based withdrawal limits
Implement max withdrawal amount based on proposer's reputation score.

**Labels**: `smart-contract`, `treasury`, `limits`

---

### SC-TR-098: Emit treasury events
Emit events for all treasury operations: deposits, proposals, approvals, executions.

**Labels**: `smart-contract`, `treasury`, `events`

---

### SC-TR-099: Add withdrawal expiration
Implement expiration for pending withdrawals after configurable timeout.

**Labels**: `smart-contract`, `treasury`, `expiration`

---

### SC-TR-100: Upgrade treasury contract WASM
Implement upgradeable contract pattern for treasury contract.

**Labels**: `smart-contract`, `treasury`, `upgrade`
