# PayTrust - Frontend Issues

## Frontend Architecture Overview

PayTrust frontend is built with Next.js 14, TypeScript, and Tailwind CSS. The dashboard displays reputation scores, payroll streams, and governance participation.

---

## Setup & Configuration (Issues 1-10)

### FE-001: Initialize Next.js project
Create Next.js 14 project with TypeScript, ESLint, and Tailwind CSS configuration. Use App Router pattern.

**Labels**: `frontend`, `setup`, `good-first-issue`

---

### FE-002: Configure Tailwind CSS theme
Set up Tailwind with PayTrust brand colors, typography scale, and dark mode support.

**Labels**: `frontend`, `setup`, `styling`

---

### FE-003: Set up ESLint and Prettier
Configure ESLint with TypeScript rules and Prettier for consistent code formatting.

**Labels**: `frontend`, `setup`, `linting`

---

### FE-004: Configure environment variables
Create `.env.example` with placeholders for Soroban RPC URL, contract IDs, and API endpoints.

**Labels**: `frontend`, `setup`, `configuration`

---

### FE-005: Set up path aliases
Configure TypeScript path aliases for clean imports (@/components, @/lib, @/hooks).

**Labels**: `frontend`, `setup`, `configuration`

---

### FE-006: Create base layout component
Implement root layout with header, sidebar navigation, and main content area.

**Labels**: `frontend`, `layout`, `core`

---

### FE-007: Implement responsive sidebar
Create collapsible sidebar that hides on mobile, shows on desktop with navigation links.

**Labels**: `frontend`, `layout`, `responsive`

---

### FE-008: Add dark mode toggle
Implement theme toggle component with localStorage persistence and system preference detection.

**Labels**: `frontend`, `theme`, `ux`

---

### FE-009: Set up loading states
Create global loading indicator and skeleton components for async operations.

**Labels**: `frontend`, `ux`, `loading`

---

### FE-010: Configure SEO metadata
Add metadata configuration for each page with proper titles and descriptions.

**Labels**: `frontend`, `seo`, `configuration`

---

## Wallet Integration (Issues 11-20)

### FE-011: Integrate Freighter wallet
Implement Freighter wallet connection with connection status display.

**Labels**: `frontend`, `wallet`, `integration`

---

### FE-012: Handle wallet connection state
Create React context for managing wallet connection status across components.

**Labels**: `frontend`, `wallet`, `state-management`

---

### FE-013: Display connected wallet address
Show truncated wallet address with copy-to-clipboard functionality.

**Labels**: `frontend`, `wallet`, `display`

---

### FE-014: Add wallet disconnect functionality
Implement disconnect button that clears connection state.

**Labels**: `frontend`, `wallet`, `actions`

---

### FE-015: Handle wallet network switching
Detect and prompt user to switch to correct Stellar network (testnet/mainnet).

**Labels**: `frontend`, `wallet`, `network`

---

### FE-016: Store wallet state in localStorage
Persist wallet connection across page reloads.

**Labels**: `frontend`, `wallet`, `persistence`

---

### FE-017: Display wallet balance
Show native XLM and token balances for connected wallet.

**Labels**: `frontend`, `wallet`, `balance`

---

### FE-018: Add transaction signing flow
Implement transaction signing modal with review and confirmation steps.

**Labels**: `frontend`, `wallet`, `transactions`

---

### FE-019: Handle transaction errors
Display user-friendly error messages for failed transactions.

**Labels**: `frontend`, `wallet`, `error-handling`

---

### FE-020: Add transaction success notifications
Show success toast with transaction hash link to explorer.

**Labels**: `frontend`, `wallet`, `notifications`

---

## Reputation Dashboard (Issues 21-40)

### FE-021: Create reputation score display
Implement large reputation score display with rank badge (bronze/silver/gold/platinum).

**Labels**: `frontend`, `reputation`, `display`

---

### FE-022: Build reputation breakdown chart
Create chart showing reputation breakdown: GitHub activity, attestations, DAO participation.

**Labels**: `frontend`, `reputation`, `charts`

---

### FE-023: Display attestation list
Show list of received attestations with attester address, category, and timestamp.

**Labels**: `frontend`, `reputation`, `list`

---

### FE-024: Add attestation filter by category
Implement filter dropdown to show attestations by category (technical, collaboration, leadership, community).

**Labels**: `frontend`, `reputation`, `filtering`

---

### FE-025: Create reputation history graph
Implement line chart showing reputation score changes over time.

**Labels**: `frontend`, `reputation`, `charts`

---

### FE-026: Display reputation percentile
Show user's percentile rank compared to all users.

**Labels**: `frontend`, `reputation`, `analytics`

---

### FE-027: Build reputation leaderboard
Create paginated leaderboard showing top users by reputation score.

**Labels**: `frontend`, `reputation`, `leaderboard`

---

### FE-028: Add search to leaderboard
Implement search functionality to find specific users in leaderboard.

**Labels**: `frontend`, `reputation`, `search`

---

### FE-029: Display delegation status
Show if user has delegated their reputation and to whom.

**Labels**: `frontend`, `reputation`, `delegation`

---

### FE-030: Create delegation interface
Build UI for delegating reputation to another address.

**Labels**: `frontend`, `reputation`, `delegation`

---

### FE-031: Add revoke delegation button
Implement button to revoke delegation and reclaim voting power.

**Labels**: `frontend`, `reputation`, `delegation`

---

### FE-032: Display delegate voting activity
Show how delegate has been voting with delegated reputation.

**Labels**: `frontend`, `reputation`, `delegation`

---

### FE-033: Create attestation submission form
Build form for verified attesters to submit new attestations.

**Labels**: `frontend`, `reputation`, `attestation`

---

### FE-034: Add attestation category selector
Implement dropdown for selecting attestation category in submission form.

**Labels**: `frontend`, `reputation`, `forms`

---

### FE-035: Validate attestation form
Add form validation for required fields and valid addresses.

**Labels**: `frontend`, `reputation`, `validation`

---

### FE-036: Display GitHub activity metrics
Show connected GitHub contribution statistics.

**Labels**: `frontend`, `reputation`, `github`

---

### FE-037: Add GitHub account connection
Implement OAuth flow to connect GitHub account for reputation boost.

**Labels**: `frontend`, `reputation`, `integration`

---

### FE-038: Display DAO participation score
Show DAO voting and proposal activity contributing to reputation.

**Labels**: `frontend`, `reputation`, `governance`

---

### FE-039: Create reputation decay notice
Display warning when reputation is decaying due to inactivity.

**Labels**: `frontend`, `reputation`, `notifications`

---

### FE-040: Build reputation comparison view
Allow users to compare their reputation breakdown with another user.

**Labels**: `frontend`, `reputation`, `comparison`

---

## Payroll Dashboard (Issues 41-65)

### FE-041: Create payroll overview card
Display total salary, current multiplier, and next payout date.

**Labels**: `frontend`, `payroll`, `display`

---

### FE-042: Show current salary multiplier
Large display of current multiplier (1.0x, 1.2x, 1.5x, 2.0x) with next threshold indicator.

**Labels**: `frontend`, `payroll`, `display`

---

### FE-043: Build multiplier bracket visualization
Create visual showing current position within multiplier brackets.

**Labels**: `frontend`, `payroll`, `visualization`

---

### FE-044: Display active streams list
Show list of active salary streams with status, rate, and claimed amount.

**Labels**: `frontend`, `payroll`, `list`

---

### FE-045: Add stream status indicators
Implement color-coded status badges (active, paused, cancelled, completed).

**Labels**: `frontend`, `payroll`, `status`

---

### FE-046: Create claim modal
Build modal for claiming accrued salary tokens with amount preview.

**Labels**: `frontend`, `payroll`, `modal`

---

### FE-047: Add claim amount calculator
Show claimable amount before transaction with estimated gas fees.

**Labels**: `frontend`, `payroll`, `calculation`

---

### FE-048: Display stream progress bar
Show visual progress of stream from start to end time.

**Labels**: `frontend`, `payroll`, `progress`

---

### FE-049: Build stream detail view
Create detailed view of single stream with all parameters and history.

**Labels**: `frontend`, `payroll`, `detail`

---

### FE-050: Add claim history table
Show paginated table of past claims with amounts and timestamps.

**Labels**: `frontend`, `payroll`, `history`

---

### FE-051: Create salary simulation calculator
Build calculator showing potential salary at different reputation levels.

**Labels**: `frontend`, `payroll`, `calculator`

---

### FE-052: Display real-time accruing amount
Show live updating counter of tokens accruing per second.

**Labels**: `frontend`, `payroll`, `real-time`

---

### FE-053: Add multi-stream claim interface
Implement batch claim for multiple active streams.

**Labels**: `frontend`, `payroll`, `batch`

---

### FE-054: Show minimum reputation warning
Display warning if user's reputation drops below payroll eligibility threshold.

**Labels**: `frontend`, `payroll`, `warnings`

---

### FE-055: Create admin payroll management view
Build admin interface for managing employee streams and base salaries.

**Labels**: `frontend`, `payroll`, `admin`

---

### FE-056: Add employee to payroll form
Create form for adding new employees with base salary and stream parameters.

**Labels**: `frontend`, `payroll`, `admin`

---

### FE-057: Remove employee confirmation modal
Build confirmation modal for removing employee with settlement preview.

**Labels**: `frontend`, `payroll`, `admin`

---

### FE-058: Display payroll fund balance
Show total tokens available for payroll distribution.

**Labels**: `frontend`, `payroll`, `admin`

---

### FE-059: Add fund payroll modal
Create modal for funding payroll contract from treasury.

**Labels**: `frontend`, `payroll`, `admin`

---

### FE-060: Build multiplier bracket configuration UI
Admin interface for configuring reputation ranges and multipliers.

**Labels**: `frontend`, `payroll`, `admin`

---

### FE-061: Create stream pause/resume buttons
Implement manual pause and resume controls for admins.

**Labels**: `frontend`, `payroll`, `admin`

---

### FE-062: Display payroll statistics
Show charts for total payroll, average salary, and distribution.

**Labels**: `frontend`, `payroll`, `analytics`

---

### FE-063: Add export payroll data
Implement CSV export of payroll history and claims.

**Labels**: `frontend`, `payroll`, `export`

---

### FE-064: Create payroll schedule display
Show configured payroll period (weekly, bi-weekly, monthly).

**Labels**: `frontend`, `payroll`, `schedule`

---

### FE-065: Build salary adjustment history
Display log of salary and multiplier changes over time.

**Labels**: `frontend`, `payroll`, `history`

---

## Governance Dashboard (Issues 66-85)

### FE-066: Create proposals list view
Display all governance proposals with status, vote counts, and time remaining.

**Labels**: `frontend`, `governance`, `proposals`

---

### FE-067: Add proposal status badges
Implement badges for active, passed, rejected, executed, expired statuses.

**Labels**: `frontend`, `governance`, `status`

---

### FE-068: Build proposal detail page
Create detailed proposal view with full description and voting interface.

**Labels**: `frontend`, `governance`, `detail`

---

### FE-069: Display voting progress bar
Show visual representation of yes/no/abstain votes.

**Labels**: `frontend`, `governance`, `voting`

---

### FE-070: Create vote casting interface
Implement yes/no/abstain buttons with vote confirmation.

**Labels**: `frontend`, `governance`, `voting`

---

### FE-071: Show user's voting power
Display user's reputation-based voting weight before voting.

**Labels**: `frontend`, `governance`, `voting`

---

### FE-072: Add voted indicator
Show indicator if user has already voted on a proposal.

**Labels**: `frontend`, `governance`, `voting`

---

### FE-073: Build create proposal form
Create form for submitting new governance proposals.

**Labels**: `frontend`, `governance`, `create`

---

### FE-074: Add proposal type selector
Implement dropdown for selecting proposal type (slashing, attester, configuration).

**Labels**: `frontend`, `governance`, `forms`

---

### FE-075: Validate proposal form
Add validation for proposal fields based on type.

**Labels**: `frontend`, `governance`, `validation`

---

### FE-076: Display quorum progress
Show progress toward quorum threshold with visual indicator.

**Labels**: `frontend`, `governance`, `quorum`

---

### FE-077: Build delegation voting view
Show delegates and their accumulated voting power.

**Labels**: `frontend`, `governance`, `delegation`

---

### FE-078: Create proposal filter by status
Implement filter to show proposals by status (all, active, passed, rejected).

**Labels**: `frontend`, `governance`, `filtering`

---

### FE-079: Add proposal search
Implement search by proposal title or description.

**Labels**: `frontend`, `governance`, `search`

---

### FE-080: Display voting history
Show user's past votes on proposals.

**Labels**: `frontend`, `governance`, `history`

---

### FE-081: Create slashing proposal form
Build specific form for creating reputation slashing proposals.

**Labels**: `frontend`, `governance`, `slashing`

---

### FE-082: Add evidence upload for slashing
Implement file upload for evidence supporting slashing proposals.

**Labels**: `frontend`, `governance`, `upload`

---

### FE-083: Display pending execution proposals
Show proposals that passed and are awaiting execution.

**Labels**: `frontend`, `governance`, `execution`

---

### FE-084: Build governance statistics dashboard
Show charts for proposal activity, participation rate, and success rate.

**Labels**: `frontend`, `governance`, `analytics`

---

### FE-085: Add governance notifications
Display alerts for new proposals and ending voting periods.

**Labels**: `frontend`, `governance`, `notifications`

---

## Components & UI (Issues 86-100)

### FE-086: Create Button component
Build reusable button with variants (primary, secondary, outline, ghost) and sizes.

**Labels**: `frontend`, `component`, `ui`

---

### FE-087: Create Modal component
Implement modal component with backdrop, close button, and animations.

**Labels**: `frontend`, `component`, `ui`

---

### FE-088: Create Card component
Build card component with header, body, and footer sections.

**Labels**: `frontend`, `component`, `ui`

---

### FE-089: Create Badge component
Implement badge component for status and category indicators.

**Labels**: `frontend`, `component`, `ui`

---

### FE-090: Create Input component
Build form input with label, error state, and helper text.

**Labels**: `frontend`, `component`, `ui`

---

### FE-091: Create Select component
Implement dropdown select with search and multi-select options.

**Labels**: `frontend`, `component`, `ui`

---

### FE-092: Create Table component
Build data table with sorting, pagination, and row actions.

**Labels**: `frontend`, `component`, `ui`

---

### FE-093: Create Toast notification component
Implement toast notifications for success, error, and info messages.

**Labels**: `frontend`, `component`, `notifications`

---

### FE-094: Create Skeleton loader component
Build skeleton components for loading states.

**Labels**: `frontend`, `component`, `loading`

---

### FE-095: Create Tooltip component
Implement tooltip for hover information.

**Labels**: `frontend`, `component`, `ui`

---

### FE-096: Create Dropdown menu component
Build dropdown menu for actions and navigation.

**Labels**: `frontend`, `component`, `ui`

---

### FE-097: Create Tabs component
Implement tab navigation for organizing content.

**Labels**: `frontend`, `component`, `ui`

---

### FE-098: Create Progress bar component
Build progress bar with percentage and label.

**Labels**: `frontend`, `component`, `ui`

---

### FE-099: Create Avatar component
Implement avatar with fallback initials and image support.

**Labels**: `frontend`, `component`, `ui`

---

### FE-100: Create empty state component
Build empty state component with illustration and action button.

**Labels**: `frontend`, `component`, `ui`
