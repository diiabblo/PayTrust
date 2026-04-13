# PayTrust - Testing Issues

## Testing Overview

PayTrust requires comprehensive testing across unit tests, integration tests, and end-to-end tests for all contracts and frontend components.

---

## Reputation Contract Tests (Issues 1-30)

### TEST-REP-001: Test reputation initialization
Write unit test verifying contract initialization sets correct admin and default parameters.

**Labels**: `testing`, `reputation`, `unit`

---

### TEST-REP-002: Test profile creation
Write test for creating new reputation profile with default score of 100.

**Labels**: `testing`, `reputation`, `unit`

---

### TEST-REP-003: Test duplicate profile creation fails
Verify that creating profile for existing address fails with appropriate error.

**Labels**: `testing`, `reputation`, `validation`

---

### TEST-REP-004: Test attestation addition
Write test for adding attestation from verified attester with category and score.

**Labels**: `testing`, `reputation`, `attestation`

---

### TEST-REP-005: Test attestation from unverified attester fails
Verify non-attester cannot submit attestations.

**Labels**: `testing`, `reputation`, `authorization`

---

### TEST-REP-006: Test attestation cooldown enforcement
Write test verifying attester cannot attest to same user within cooldown period.

**Labels**: `testing`, `reputation`, `rate-limiting`

---

### TEST-REP-007: Test reputation score calculation
Write test verifying weighted sum of attestations, GitHub, and DAO scores.

**Labels**: `testing`, `reputation`, `calculation`

---

### TEST-REP-008: Test reputation decay
Write test verifying reputation decreases over time when no new attestations.

**Labels**: `testing`, `reputation`, `decay`

---

### TEST-REP-009: Test reputation floor
Verify reputation cannot decay below minimum floor value.

**Labels**: `testing`, `reputation`, `decay`

---

### TEST-REP-010: Test reputation slash via governance
Write test for governance-executed reputation reduction.

**Labels**: `testing`, `reputation`, `governance`

---

### TEST-REP-011: Test slash cannot go below zero
Verify reputation remains non-negative after slashing.

**Labels**: `testing`, `reputation`, `validation`

---

### TEST-REP-012: Test delegation creation
Write test for delegating reputation voting power.

**Labels**: `testing`, `reputation`, `delegation`

---

### TEST-REP-013: Test delegation revocation
Write test for revoking delegation and reclaiming voting power.

**Labels**: `testing`, `reputation`, `delegation`

---

### TEST-REP-014: Test double delegation fails
Verify user cannot delegate to multiple addresses simultaneously.

**Labels**: `testing`, `reputation`, `validation`

---

### TEST-REP-015: Test self-delegation fails
Write test preventing users from delegating to themselves.

**Labels**: `testing`, `reputation`, `validation`

---

### TEST-REP-016: Test attester status setting
Write test for admin setting attester verification status.

**Labels**: `testing`, `reputation`, `admin`

---

### TEST-REP-017: Test attester removal
Write test for admin removing attester privileges.

**Labels**: `testing`, `reputation`, `admin`

---

### TEST-REP-018: Test non-admin cannot set attester
Verify only admin can modify attester status.

**Labels**: `testing`, `reputation`, `authorization`

---

### TEST-REP-019: Test reputation query functions
Write tests for get_reputation, get_attestations, get_leaderboard query functions.

**Labels**: `testing`, `reputation`, `query`

---

### TEST-REP-020: Test leaderboard pagination
Write test verifying leaderboard returns correct page of results.

**Labels**: `testing`, `reputation`, `pagination`

---

### TEST-REP-021: Test category weight configuration
Write test for setting and applying category weights in score calculation.

**Labels**: `testing`, `reputation`, `configuration`

---

### TEST-REP-022: Test decay configuration
Write test for setting decay rate and interval.

**Labels**: `testing`, `reputation`, `configuration`

---

### TEST-REP-023: Test batch decay operation
Write test for applying decay to all profiles in batch.

**Labels**: `testing`, `reputation`, `batch`

---

### TEST-REP-024: Test max reputation cap
Verify reputation cannot exceed configured maximum.

**Labels**: `testing`, `reputation`, `limits`

---

### TEST-REP-025: Test attestation category validation
Verify only valid categories can be used in attestations.

**Labels**: `testing`, `reputation`, `validation`

---

### TEST-REP-026: Test reputation history tracking
Write test verifying history entries are created for score changes.

**Labels**: `testing`, `reputation`, `history`

---

### TEST-REP-027: Test percentile calculation
Write test for reputation percentile rank calculation.

**Labels**: `testing`, `reputation`, `analytics`

---

### TEST-REP-028: Test minimum reputation threshold
Write test for minimum reputation check for payroll eligibility.

**Labels**: `testing`, `reputation`, `eligibility`

---

### TEST-REP-029: Test bulk attestation import
Write test for admin importing attestations during migration.

**Labels**: `testing`, `reputation`, `migration`

---

### TEST-REP-030: Test contract upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `reputation`, `upgrade`

---

## Payroll Contract Tests (Issues 31-60)

### TEST-PAY-031: Test payroll initialization
Write test for initializing payroll contract with admin and treasury.

**Labels**: `testing`, `payroll`, `initialization`

---

### TEST-PAY-032: Test stream creation
Write test for creating reputation-weighted salary stream.

**Labels**: `testing`, `payroll`, `streaming`

---

### TEST-PAY-033: Test multiplier calculation
Write test verifying correct multiplier for each reputation bracket.

**Labels**: `testing`, `payroll`, `calculation`

---

### TEST-PAY-034: Test claim execution
Write test for claiming accrued salary tokens.

**Labels**: `testing`, `payroll`, `claim`

---

### TEST-PAY-035: Test claim with nothing accrued
Verify claim fails when nothing is yet claimable.

**Labels**: `testing`, `payroll`, `validation`

---

### TEST-PAY-036: Test stream update on reputation change
Write test verifying stream rate adjusts when reputation changes.

**Labels**: `testing`, `payroll`, `dynamic`

---

### TEST-PAY-037: Test automatic pause on reputation drop
Write test verifying stream pauses when reputation falls below threshold.

**Labels**: `testing`, `payroll`, `automation`

---

### TEST-PAY-038: Test stream resume after recovery
Write test for resuming stream after reputation recovers.

**Labels**: `testing`, `payroll`, `recovery`

---

### TEST-PAY-039: Test stream cancellation
Write test for cancelling stream and returning unstreamed tokens.

**Labels**: `testing`, `payroll`, `cancellation`

---

### TEST-PAY-040: Test cancellation distributes claimable to recipient
Verify cancelled stream pays accrued amount to recipient.

**Labels**: `testing`, `payroll`, `distribution`

---

### TEST-PAY-041: Test set base salary
Write test for admin setting employee base salary.

**Labels**: `testing`, `payroll`, `admin`

---

### TEST-PAY-042: Test set multiplier brackets
Write test for configuring reputation ranges and multipliers.

**Labels**: `testing`, `payroll`, `configuration`

---

### TEST-PAY-043: Test add employee
Write test for adding new employee to payroll.

**Labels**: `testing`, `payroll`, `employee-management`

---

### TEST-PAY-044: Test remove employee
Write test for removing employee and settling final payment.

**Labels**: `testing`, `payroll`, `employee-management`

---

### TEST-PAY-045: Test non-admin cannot add employee
Verify only admin can add employees.

**Labels**: `testing`, `payroll`, `authorization`

---

### TEST-PAY-046: Test get stream details
Write test for stream query function returning correct data.

**Labels**: `testing`, `payroll`, `query`

---

### TEST-PAY-047: Test get claimable amount
Write test verifying correct claimable calculation at different timestamps.

**Labels**: `testing`, `payroll`, `calculation`

---

### TEST-PAY-048: Test fund payroll contract
Write test for treasury funding the payroll contract.

**Labels**: `testing`, `payroll`, `funding`

---

### TEST-PAY-049: Test get balance
Write test for balance query function.

**Labels**: `testing`, `payroll`, `query`

---

### TEST-PAY-050: Test set minimum reputation threshold
Write test for configuring minimum reputation for eligibility.

**Labels**: `testing`, `payroll`, `configuration`

---

### TEST-PAY-051: Test token transfer on claim
Write test verifying actual token transfer occurs on claim.

**Labels**: `testing`, `payroll`, `token-integration`

---

### TEST-PAY-052: Test token escrow on stream creation
Write test verifying tokens are escrowed when stream is created.

**Labels**: `testing`, `payroll`, `token-integration`

---

### TEST-PAY-053: Test manual pause stream
Write test for admin pausing a stream.

**Labels**: `testing`, `payroll`, `pause`

---

### TEST-PAY-054: Test manual resume stream
Write test for admin resuming a paused stream.

**Labels**: `testing`, `payroll`, `resume`

---

### TEST-PAY-055: Test pause cannot claim
Verify no claims possible while stream is paused.

**Labels**: `testing`, `payroll`, `validation`

---

### TEST-PAY-056: Test batch claim
Write test for claiming from multiple streams at once.

**Labels**: `testing`, `payroll`, `batch`

---

### TEST-PAY-057: Test stream creation validation
Write test for parameter validation (start < end, valid token, positive amount).

**Labels**: `testing`, `payroll`, `validation`

---

### TEST-PAY-058: Test max salary cap
Write test verifying salary cannot exceed configured maximum.

**Labels**: `testing`, `payroll`, `limits`

---

### TEST-PAY-059: Test payroll schedule configuration
Write test for configuring payroll period.

**Labels**: `testing`, `payroll`, `scheduling`

---

### TEST-PAY-060: Test payroll contract upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `payroll`, `upgrade`

---

## Governance Contract Tests (Issues 61-85)

### TEST-GOV-061: Test governance initialization
Write test for initializing governance with admin and parameters.

**Labels**: `testing`, `governance`, `initialization`

---

### TEST-GOV-062: Test create slashing proposal
Write test for creating reputation slashing proposal.

**Labels**: `testing`, `governance`, `proposals`

---

### TEST-GOV-063: Test vote with reputation weight
Write test verifying vote counts proportional to reputation.

**Labels**: `testing`, `governance`, `voting`

---

### TEST-GOV-064: Test double vote fails
Verify user cannot vote twice on same proposal.

**Labels**: `testing`, `governance`, `validation`

---

### TEST-GOV-065: Test finalize proposal that passes
Write test for finalizing proposal with sufficient yes votes.

**Labels**: `testing`, `governance`, `execution`

---

### TEST-GOV-066: Test finalize proposal that fails
Write test for finalizing proposal with insufficient yes votes.

**Labels**: `testing`, `governance`, `execution`

---

### TEST-GOV-067: Test quorum not reached
Write test verifying proposal fails if quorum not met.

**Labels**: `testing`, `governance`, `quorum`

---

### TEST-GOV-068: Test finalize before voting ends fails
Verify cannot finalize proposal during active voting period.

**Labels**: `testing`, `governance`, `validation`

---

### TEST-GOV-069: Test execute passed proposal
Write test for executing approved slashing proposal.

**Labels**: `testing`, `governance`, `execution`

---

### TEST-GOV-070: Test execute failed proposal fails
Verify cannot execute rejected proposal.

**Labels**: `testing`, `governance`, `validation`

---

### TEST-GOV-071: Test create attester promotion proposal
Write test for proposing attester promotion.

**Labels**: `testing`, `governance`, `proposals`

---

### TEST-GOV-072: Test create attester demotion proposal
Write test for proposing attester removal.

**Labels**: `testing`, `governance`, `proposals`

---

### TEST-GOV-073: Test set quorum threshold
Write test for configuring quorum percentage.

**Labels**: `testing`, `governance`, `configuration`

---

### TEST-GOV-074: Test set voting duration
Write test for configuring voting period length.

**Labels**: `testing`, `governance`, `configuration`

---

### TEST-GOV-075: Test set execution delay
Write test for configuring delay before execution.

**Labels**: `testing`, `governance`, `configuration`

---

### TEST-GOV-076: Test proposal query functions
Write tests for get_proposal, get_vote, get_active_proposals.

**Labels**: `testing`, `governance`, `query`

---

### TEST-GOV-077: Test cancel proposal
Write test for proposer cancelling their proposal.

**Labels**: `testing`, `governance`, `cancellation`

---

### TEST-GOV-078: Test cancel after voting starts fails
Verify cannot cancel once voting has begun.

**Labels**: `testing`, `governance`, `validation`

---

### TEST-GOV-079: Test abstain vote
Write test for abstain vote counting toward quorum.

**Labels**: `testing`, `governance`, `voting`

---

### TEST-GOV-080: Test voting with delegated reputation
Write test verifying vote weight includes delegated reputation.

**Labels**: `testing`, `governance`, `delegation`

---

### TEST-GOV-081: Test minimum reputation for proposal creation
Write test verifying minimum reputation requirement.

**Labels**: `testing`, `governance`, `thresholds`

---

### TEST-GOV-082: Test slashing amount range enforcement
Write test verifying proposed slash within configured range.

**Labels**: `testing`, `governance`, `limits`

---

### TEST-GOV-083: Test emergency pause
Write test for pausing governance during emergency.

**Labels**: `testing`, `governance`, `security`

---

### TEST-GOV-084: Test payroll configuration proposal
Write test for proposing changes to payroll parameters.

**Labels**: `testing`, `governance`, `proposals`

---

### TEST-GOV-085: Test governance contract upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `governance`, `upgrade`

---

## Treasury Contract Tests (Issues 86-100)

### TEST-TR-086: Test treasury initialization
Write test for initializing treasury with signers and threshold.

**Labels**: `testing`, `treasury`, `initialization`

---

### TEST-TR-087: Test propose withdrawal
Write test for creating withdrawal request.

**Labels**: `testing`, `treasury`, `withdrawal`

---

### TEST-TR-088: Test approve withdrawal
Write test for signer approving withdrawal request.

**Labels**: `testing`, `treasury`, `approval`

---

### TEST-TR-089: Test execute after threshold
Write test verifying execution when enough approvals received.

**Labels**: `testing`, `treasury`, `execution`

---

### TEST-TR-090: Test execute before threshold fails
Verify cannot execute before enough approvals.

**Labels**: `testing`, `treasury`, `validation`

---

### TEST-TR-091: Test cancel withdrawal
Write test for proposer cancelling withdrawal request.

**Labels**: `testing`, `treasury`, `cancellation`

---

### TEST-TR-092: Test add signer
Write test for admin adding new authorized signer.

**Labels**: `testing`, `treasury`, `signer-management`

---

### TEST-TR-093: Test remove signer
Write test for admin removing signer.

**Labels**: `testing`, `treasury`, `signer-management`

---

### TEST-TR-094: Test set threshold
Write test for changing approval threshold.

**Labels**: `testing`, `treasury`, `configuration`

---

### TEST-TR-095: Test fund treasury
Write test for depositing tokens to treasury.

**Labels**: `testing`, `treasury`, `funding`

---

### TEST-TR-096: Test get balance
Write test for balance query function.

**Labels**: `testing`, `treasury`, `query`

---

### TEST-TR-097: Test get pending withdrawals
Write test for querying active withdrawal requests.

**Labels**: `testing`, `treasury`, `query`

---

### TEST-TR-098: Test reputation-based withdrawal limits
Write test verifying max withdrawal based on reputation.

**Labels**: `testing`, `treasury`, `limits`

---

### TEST-TR-099: Test withdrawal expiration
Write test for automatic expiration of pending withdrawals.

**Labels**: `testing`, `treasury`, `expiration`

---

### TEST-TR-100: Test treasury contract upgrade
Write test for WASM upgrade functionality.

**Labels**: `testing`, `treasury`, `upgrade`
