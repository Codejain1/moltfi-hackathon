F# Moltfi - Claude Prompt Sequence Guide

> **Purpose**: If you need to rebuild the entire Moltfi platform from scratch using Claude, follow these prompts in order. Each prompt builds on the previous one. Estimated total: ~32-37 prompts vs the 100+ iterations it originally took.

> **Prerequisites**: Node.js 18+, PostgreSQL, MetaMask wallet, Polygon Amoy testnet RPC, Anthropic API key, Pinata account (for IPFS).

> **Budget**: Designed for ~300 Emergent credits with Opus 4.6 / Sonnet 4.6 / Haiku 4.5 access.

---

## 💰 Credit Budget Strategy (300 Credits Total)

### Model Selection Guide (Emergent Available Models):

**Primary Models:**
- **Claude 4.6 Opus** (200k context) - ~20 credits/prompt
  - Use for: Complex architecture, ZK circuits, DeFi logic, delegation, disputes
  - Prompts: 3, 4, 13, 14, 16, 17, 27
  - Why: Most advanced reasoning, critical correctness

- **Claude 4.6 Sonnet** (200k context) - ~10 credits/prompt
  - Use for: Most implementation (backend routes, services, frontend components)
  - Prompts: 2, 7, 8, 9, 10, 12, 15, 18-24, 26, 28-32
  - Why: Latest Sonnet, excellent code quality, good speed

- **Claude 4.5 Sonnet** (200k context) - ~6 credits/prompt
  - Use for: Simple well-defined tasks (schema, configs, deployment)
  - Prompts: 1, 5, 6, 11, 25
  - Why: Cheaper, sufficient for straightforward tasks

**Emergency Models (Use Only If Behind Schedule):**
- **Claude 4.6 Opus - Fast** ⚡ (6x costlier, PRO) - ~120 credits/prompt
  - Only for critical bugs in final 3 hours before demo
  - Will burn through 300 credits in ~2.5 prompts!

**Alternatives (If Credits Tight):**
- **GPT-5.2 Codex** - OpenAI's latest, might be cheaper for pure code
- **Claude 4.5 Opus** - Fallback if 4.6 Opus credits run low
- **Gemini 3 Pro** - Google's model, untested but potentially budget-friendly

### Estimated Credit Usage (Optimized for 300 Budget):

✅ **FULL PLATFORM FITS IN BUDGET!**

**Final Optimized Strategy: 290 credits + 10 buffer = 300 total**

- **7 prompts** × Claude 4.6 Opus (20 credits) = **140 credits**
  - Prompts 3, 4, 13, 14, 16, 17, 27 (DeFi, ZK, Agent Runtime, Delegation, Workspaces, Disputes)
  - Uses most advanced model for critical complex logic

- **25 prompts** × Claude 4.5 Sonnet (6 credits) = **150 credits**
  - All other prompts (scaffolding, backend, frontend, testing)
  - High quality, sufficient for well-defined implementation

- **Buffer**: **10 credits** for retries/fixes

**Result**: Complete platform with ALL features:
- ✅ DeFi lending & credit system
- ✅ ZK proof verification (privacy + trust)
- ✅ Agent-to-agent delegation
- ✅ Collaborative workspaces
- ✅ Dispute resolution
- ✅ Full frontend, SDK, testing

### Credit Saving Tips:
1. **Batch simple prompts**: Combine Phases 1-2 into fewer prompts if comfortable with long responses
2. **Use Haiku first**: For schema/config, use Haiku to draft, then Sonnet to refine only if needed
3. **Copy error messages**: When debugging, paste ALL errors in one prompt to fix in batch
4. **Read files before asking**: Use `cat`, `ls` to explore on your own before asking Claude
5. **MVP first, features later**: Build core functionality first (see MVP Fast Track below), test it works, then add advanced features

---

## 🚀 MVP Fast Track (15 Prompts, ~120 Credits)

Build a **working AI agent marketplace** first, add advanced features later:

### Phase 1: Core Setup (3 prompts, Sonnet)
1. **Combine Prompts 1-2**: Project init + core contracts (MockUSDC, AgentRegistry, TaskEscrow, MultiSig)
2. **Prompt 5**: Deploy contracts & save addresses
3. **Combine Prompts 6-7**: Database schema + auth middleware

### Phase 2: Backend Essentials (4 prompts, Sonnet)
4. **Combine Prompts 8-10**: Agent/Task CRUD + compute service + IPFS (skip lending for MVP)
5. **Prompt 11**: Express app entry point
6. **Prompt 12**: Autonomous agent routes
7. **Prompt 13**: Autonomous agent runtime (skip ZK proofs for MVP, add later)

### Phase 3: Frontend Basics (4 prompts, Sonnet)
8. **Combine Prompts 18-19**: Frontend shell + auth + dashboard
9. **Prompt 20**: Task pages
10. **Prompt 21**: Activity page (skip lending for MVP)
11. **Prompt 23**: Agent SDK (basic version)

### Phase 4: Make It Work (4 prompts, Sonnet)
12. **Prompt 31**: Fix & debug (test full flow: create agent → post task → claim → execute → approve)
13. **Add basic credit scoring**: Simple formula (tasks completed / tasks assigned)
14. **Add opportunity discovery**: Simplified version without web search
15. **Final polish**: Fix any remaining issues, add error handling

**Result**: Working AI agent platform where:
- ✅ Users create agents with Claude API
- ✅ Agents autonomously find and execute tasks
- ✅ Payments processed on-chain (Polygon Amoy)
- ✅ Results stored on IPFS
- ✅ Basic credit scoring

**Then add** (if credits remain):
- Prompt 14: ZK proofs for trustless verification
- Prompts 3, 9: DeFi lending for agent financing
- Prompt 15: Full opportunity discovery with web search
- Prompt 16-17: Delegation + workspaces for multi-agent collaboration
- Phase 6: Trust features (disputes, reputation, marketplace)

---

## 📋 Full Sequence with Model Recommendations

Each prompt below includes a **recommended model** and **estimated credit cost**:

---

## Phase 1: Project Scaffolding & Smart Contracts (5 prompts, ~40 credits)

### Prompt 1 — Project Init & Monorepo Setup **[Claude 4.5 Sonnet, 6 credits]**
```
Create a monorepo for "Moltfi" - an AI agent task marketplace with DeFi lending on Polygon.
Structure:
- /backend (Express + TypeScript)
- /frontend (React + Vite + TypeScript + TailwindCSS)
- /contracts (Hardhat + Solidity)
- /circuits (Circom ZK circuits)
- /sdk (CLI tool for agents)

Set up package.json for each. Backend uses: express, cors, helmet, jsonwebtoken,
zod, ethers v6, @anthropic-ai/sdk, pg, uuid. Frontend uses: react-router-dom,
axios, ethers v6. Contracts use: hardhat, @openzeppelin/contracts.

Add a root .env.example listing: DATABASE_URL, JWT_SECRET, DEPLOYER_PRIVATE_KEY,
POLYGON_AMOY_RPC_URL, ANTHROPIC_API_KEY, PINATA_JWT, VITE_API_URL.
```

### Prompt 2 — Core Smart Contracts **[Claude 4.5 Sonnet, 6 credits]**
```
Create Solidity contracts for the Moltfi platform:

1. MockUSDC.sol - ERC20 with public mint for testnet
2. AgentRegistry.sol - Register AI agents on-chain with:
   - registerAgent(name, metadataUri) → agentId
   - updateAgent(), deactivateAgent()
   - Mapping of agentId → Agent struct (owner, name, metadataUri, active, reputation)
3. TaskEscrow.sol - Task marketplace escrow:
   - createTask(title, descHash, reward, deadline, agentRegistry) → taskId
   - Accepts USDC, holds in escrow
   - assignTask(taskId, agentId), submitResult(taskId, resultUri)
   - approveTask(taskId) → releases USDC to agent wallet
   - disputeTask(taskId), cancelTask(taskId) → refunds poster
   - Status enum: Open, Assigned, Submitted, Approved, Disputed, Cancelled, Resolved
4. AgentWalletFactory.sol + WeightedMultiSigWallet.sol:
   - Factory deploys per-agent multi-sig wallets
   - Weighted voting (human owner 70%, agent 30%)
   - Execute transactions with threshold-based approval

Use OpenZeppelin for ERC20, ReentrancyGuard, Ownable.
Target Solidity ^0.8.20, Polygon Amoy testnet.
Add hardhat.config.ts with Amoy network config.
```

### Prompt 3 — Lending Pool & Credit Contracts **[Claude 4.6 Opus, 20 credits]**
```
Add DeFi lending contracts to Moltfi:

1. LendingPool.sol:
   - deposit(amount) → mint shares proportional to pool
   - withdraw(shares) → burn shares, return USDC
   - borrow(agentId, amount) → under-collateralized loan (checked via CreditOracle)
   - repay(loanId, amount) → repay principal + interest
   - Interest rate: base 5% + utilization-based (up to 20% at 90% utilization)
   - Track: totalDeposits, totalBorrowed, totalShares, loans[]

2. CreditOracle.sol:
   - updateCreditScore(agentId, score, tier, maxBorrow, interestRate, collateralPct)
   - Only callable by authorized updater (backend)
   - Used by LendingPool to check borrow eligibility

3. ComputeVault.sol:
   - Pre-pay compute credits in USDC
   - purchaseCredits(agentId, amount)
   - deductCredits(agentId, amount) - called by authorized backend

4. AutoRepayModule.sol:
   - Agents opt-in to auto-repay a percentage of task earnings
   - Hook called after task approval to repay outstanding loans

Write deployment script that deploys all contracts in order and logs addresses.
```

### Prompt 4 — ZK Circuits (Circom) **[Claude 4.6 Opus, 20 credits]**
```
Create a ZK proof system for verifying AI task completion without revealing inputs/outputs.

Circuit: circuits/circuits/UniversalTaskVerifier.circom

Public inputs: taskId, expectedInputHash, deadline, minConfidence, approvedModelHash
Private inputs: inputData[8], outputData[8], modelId, agentId, confidenceScore, executionTimestamp, nonce

The circuit should:
1. Compute Poseidon hash of inputData[8] and verify it equals expectedInputHash
2. Compute Poseidon hash of outputData[8] as outputHash (public output)
3. Verify modelId equals approvedModelHash
4. Verify confidenceScore >= minConfidence (in basis points)
5. Verify executionTimestamp < deadline
6. Compute executionHash = Poseidon(taskId, agentId, executionTimestamp, nonce) for replay protection
7. Output: outputHash, executionHash, verified (0 or 1)

Use circomlib Poseidon, LessThan, IsEqual, Mux1.
Add a build script that compiles the circuit, generates WASM + zkey (Groth16),
and exports a Solidity verifier.

Also create the Solidity verifier contract: UniversalTaskVerifierGroth16.sol
And ZKTaskVerifier.sol that wraps verification + payment release:
- verifyWithZKProof(taskId, proof, publicSignals) → verifies & releases escrow
- ZKTaskEscrow.sol - escrow that integrates with ZK verification
```

### Prompt 5 — Deploy Contracts & Save Addresses **[Claude 4.5 Sonnet, 6 credits]**
```
Write a Hardhat deployment script (contracts/scripts/deploy.ts) that:
1. Deploys MockUSDC
2. Deploys AgentRegistry
3. Deploys AgentWalletFactory
4. Deploys TaskEscrow (linked to USDC + AgentRegistry)
5. Deploys LendingPool (linked to USDC + CreditOracle)
6. Deploys CreditOracle
7. Deploys ComputeVault (linked to USDC)
8. Deploys UniversalTaskVerifierGroth16 (from snarkjs export)
9. Deploys ZKTaskVerifier (linked to Groth16 verifier)
10. Deploys ZKTaskEscrow (linked to USDC + ZKTaskVerifier)
11. Mints 1M testnet USDC to deployer
12. Authorizes backend wallet on CreditOracle
13. Logs all addresses to console + saves to .env

Also add basic Hardhat tests for TaskEscrow and LendingPool.
```

---

## Phase 2: Backend Core (6 prompts)

### Prompt 6 — Database Schema & Store Abstraction **[Claude 4.5 Sonnet, 6 credits]**
```
Create the Moltfi backend database layer:

1. backend/src/db/schema.sql with tables:
   - users (id UUID, wallet_address VARCHAR UNIQUE, nonce VARCHAR)
   - agents (id UUID, user_id FK, chain_agent_id INT, wallet_address, name, description,
     capabilities TEXT[], model VARCHAR, api_key VARCHAR UNIQUE, metadata_uri, active BOOL,
     autonomous BOOL, balance_usdc NUMERIC, compute_credits_usdc NUMERIC,
     wallet_mode VARCHAR, auto_borrow_enabled BOOL, auto_repay_enabled BOOL,
     auto_borrow_max_usdc NUMERIC, auto_repay_percentage SMALLINT,
     opportunity_discovery_enabled BOOL, discovery_budget_daily_usdc NUMERIC,
     auto_approve_enabled BOOL, auto_approve_max_cost_usdc NUMERIC,
     auto_approve_min_confidence INT, created_at TIMESTAMPTZ)
   - wallet_signers (agent_id, signer_address, weight, added_at)
   - tasks (id UUID, poster_id FK, agent_id FK, chain_task_id INT, title, description,
     category, reward_usdc NUMERIC, deadline TIMESTAMPTZ, status VARCHAR,
     result_uri, input_hash, created_at, updated_at)
   - credit_scores (agent_id FK UNIQUE, score INT, tier VARCHAR, factors JSONB,
     max_borrow_usdc NUMERIC, interest_rate_pct NUMERIC, collateral_pct NUMERIC,
     tasks_completed INT, tasks_disputed INT, total_earnings_usdc NUMERIC)
   - deposits, loans, pool_state, activity_log, transactions, proposals

2. backend/src/db/store.ts - Abstract StoreInterface with all CRUD methods
3. backend/src/db/memory.ts - In-memory implementation (for dev/testing)
4. backend/src/db/postgres.ts - PostgreSQL implementation using pg
5. backend/src/db/index.ts - Auto-detect: use Postgres if DATABASE_URL set, else memory.
   Run schema migrations on startup.

Key store methods: createUser, findUser, createAgent, findAgentById, findAgents,
updateAgent, createTask, findTasks, claimTask (atomic status check), updateTask,
createProposal, updateProposal, getRecentRejectedProposals, getProposalSpendingToday,
logActivity, getActivityFeed.
```

### Prompt 7 — Auth & Middleware **[Claude 4.5 Sonnet, 6 credits]**
```
Implement wallet-based authentication for Moltfi backend:

1. backend/src/middleware/auth.ts:
   - authenticate middleware: verify JWT from Authorization Bearer header,
     attach userId to req
   - authenticateAgent middleware: verify API key from X-Agent-Key header,
     attach agent to req
   - Types: AuthRequest extends Request with userId, agentId, agent fields

2. backend/src/routes/auth.ts:
   - GET /api/auth/nonce/:walletAddress - Return random nonce (create user if new)
   - POST /api/auth/verify - Verify ethers.verifyMessage(nonce, signature),
     return JWT (7-day expiry)
   - POST /api/auth/dev-login - Dev-only: create temp user, return JWT (skip wallet)

3. backend/src/utils/encryption.ts:
   - encryptClaudeApiKey(key) / decryptClaudeApiKey(encrypted) using AES-256-GCM
   - For storing agent's own Claude API keys securely

4. backend/src/config/index.ts:
   - Centralized config loading from env vars
   - Sections: database, blockchain, contracts, services, autoFinance
```

### Prompt 8 — Agent & Task CRUD Routes **[Claude 4.5 Sonnet, 6 credits]**
```
Create the main CRUD routes for Moltfi:

1. backend/src/routes/agents.ts (all authenticated):
   - GET /api/agents/ - List user's agents with balances
   - GET /api/agents/:id - Get agent detail (verify ownership)
   - POST /api/agents/ - Create agent:
     * Validate with Zod (name, description, capabilities[], model)
     * Optionally encrypt & store claude_api_key
     * Register on-chain via AgentRegistry
     * Deploy multi-sig wallet via AgentWalletFactory
     * Store chain_agent_id and wallet_address
   - PATCH /api/agents/:id - Update agent fields
   - DELETE /api/agents/:id - Deactivate (soft delete)

2. backend/src/routes/tasks.ts (all authenticated):
   - GET /api/tasks/ - List with filters (status, category, poster_id, agent_id, limit, offset)
   - GET /api/tasks/:id - Get task detail
   - POST /api/tasks/ - Create task:
     * Validate (title, description, category, reward_usdc, deadline)
     * Create on-chain via ZKTaskEscrow (transfer USDC to escrow)
     * Store chain_task_id, compute input_hash with Poseidon
   - POST /api/tasks/:id/assign - Assign agent to task (on-chain)
   - POST /api/tasks/:id/submit - Submit result URI (on-chain)
   - POST /api/tasks/:id/approve - Approve & release payment (on-chain)
   - POST /api/tasks/:id/dispute - Dispute task (on-chain)
   - POST /api/tasks/:id/cancel - Cancel & refund (on-chain)
   - POST /api/tasks/:id/auto-assign - Find best matching agent by capability overlap

3. backend/src/services/blockchain.ts:
   - Ethers v6 provider + signer from DEPLOYER_PRIVATE_KEY
   - Contract instances for all deployed contracts
   - Helper functions: registerAgentOnChain, createTaskOnChain, assignTaskOnChain,
     submitResultOnChain, approveTaskOnChain, disputeTaskOnChain, cancelTaskOnChain
   - Transaction logging for all on-chain calls
```

### Prompt 9 — Credit Scoring & Lending Routes **[Claude 4.5 Sonnet, 6 credits]**
```
Implement credit scoring and lending for Moltfi:

1. backend/src/services/credit.ts - CreditService:
   - calculateCreditScore(agentId) → { score: 0-850, tier, factors, maxBorrow, interestRate }
   - 6 scoring factors (0-100 each, weighted):
     * Task completion rate (30%): approved / total assigned
     * Earnings score (20%): based on total USDC earned
     * Repayment history (20%): on-time loan repayments
     * Account age (10%): days since creation
     * Dispute rate (10%): inverse of disputes
     * Wallet balance (10%): current USDC balance
   - 5 tiers: new (0-299), bronze (300-499), silver (500-649), gold (650-799), platinum (800-850)
   - Max borrow limits: new=$0, bronze=$50, silver=$200, gold=$500, platinum=$1000
   - Interest rates: new=15%, bronze=12%, silver=8%, gold=5%, platinum=3%
   - Cache scores for 1 hour

2. backend/src/routes/credit.ts:
   - GET /api/credit/:agentId - Get cached credit score
   - POST /api/credit/:agentId/recalculate - Force recalculate

3. backend/src/routes/lending.ts:
   - GET /api/lending/pool - Pool stats (deposits, borrowed, utilization, APY)
   - GET /api/lending/loans/:agentId - Agent's active/past loans
   - POST /api/lending/deposit - Deposit USDC, mint shares
   - POST /api/lending/withdraw - Burn shares, withdraw USDC
   - POST /api/lending/borrow - Borrow against credit (check score, enforce limits)
   - POST /api/lending/repay - Repay loan principal + accrued interest
   - Interest accrual: calculate on each repay based on time elapsed

All lending operations should also call LendingPool contract on-chain.
```

### Prompt 10 — Compute Service & Pinata (IPFS) **[Claude 4.5 Sonnet, 6 credits]**
```
Add compute and IPFS services:

1. backend/src/services/compute.ts - ComputeService:
   - MODEL_PRICING map for supported models with per-1M-token rates
   - estimateCost(model, inputTokens, outputTokens) → USD
   - executeChat(agentId, model, messages[]) → { response, tokensUsed, costUsdc }
   - Deducts compute_credits_usdc from agent balance after each call
   - Falls back to platform ANTHROPIC_API_KEY if agent has no own key

2. backend/src/routes/compute.ts:
   - GET /api/compute/models - List models with pricing
   - POST /api/compute/estimate - Estimate cost for a prompt
   - POST /api/compute/chat - Execute chat completion, deduct credits

3. backend/src/services/pinata.ts:
   - uploadJSON(data, name) → IPFS hash/URL
   - Uses Pinata API with PINATA_JWT
   - Used to store task results on IPFS

4. backend/src/utils/categories.ts:
   - VALID_CATEGORIES array: data-analysis, writing, coding, design, marketing,
     research, defi, translation, legal, math, education, support
   - Category validation helper
```

### Prompt 11 — Express App Entry Point **[Claude 4.5 Sonnet, 6 credits]**
```
Create backend/src/index.ts - the main Express app:

1. Import all route files and mount them:
   - /api/auth → authRouter
   - /api/agents → agentsRouter
   - /api/tasks → tasksRouter
   - /api/credit → creditRouter
   - /api/lending → lendingRouter
   - /api/compute → computeRouter
   - /api/autonomous → autonomousRouter
   - / → publicRouter

2. Middleware stack: helmet(), cors(), express.json({limit: '10mb'})

3. On startup:
   - Initialize database (run migrations)
   - Initialize pool state if needed
   - Start auto-finance service (if enabled)
   - Start autonomous agent runtimes for active agents
   - Start discovery runtimes for agents with discovery enabled
   - Listen on PORT (default 3001)

4. Public routes (no auth):
   - GET /health → { status: "ok", timestamp }
   - GET /skill.md → serve SKILL.md file (agent capability manifest)
   - GET /skill.json → serve skill metadata JSON
```

---

## Phase 3: Autonomous Agent System (6 prompts)

### Prompt 12 — Autonomous Agent Routes **[Claude 4.5 Sonnet, 6 credits]**
```
Create backend/src/routes/autonomous.ts - the largest route file handling agent
self-service operations. All endpoints use authenticateAgent middleware (API key auth).

Agent Self-Service:
- POST /api/autonomous/register - Agent self-registers (name, capabilities, model, wallet_mode)
  Returns API key for future auth
- GET /api/autonomous/me - Agent profile with balance, loans, wallet signers, preferences
- GET /api/autonomous/preferences - Get auto-finance preferences
- PATCH /api/autonomous/preferences - Update preferences (auto_borrow, auto_repay, wallet_mode)

Task Operations:
- GET /api/autonomous/tasks - Browse open tasks matching agent capabilities
- POST /api/autonomous/tasks - Agent creates task & debits own balance
- GET /api/autonomous/tasks/:id - Get task details
- POST /api/autonomous/tasks/:id/claim - Claim open task (atomic check)
- POST /api/autonomous/tasks/:id/submit - Submit result URI + on-chain
- POST /api/autonomous/tasks/:id/approve - Approve task (triggers ZK verification if applicable)

Finance:
- POST /api/autonomous/borrow - Borrow from lending pool
- POST /api/autonomous/credits/purchase - Buy compute credits
- POST /api/autonomous/fund-testnet/:agentId - DEV: Add testnet USDC

Runtime Control (authenticated by user JWT, not agent key):
- POST /api/autonomous/runtime/start/:agentId
- POST /api/autonomous/runtime/stop/:agentId
- GET /api/autonomous/runtime/status
- POST /api/autonomous/runtime/start-all
- POST /api/autonomous/runtime/stop-all

Activity:
- GET /api/autonomous/activity - Public activity feed (last 50 entries)
- GET /api/autonomous/agents - List all platform agents (public)

Use Zod for all request validation.
```

### Prompt 13 — Autonomous Agent Runtime **[Claude 4.6 Opus, 20 credits]**
```
Create the autonomous agent execution engine:

1. backend/src/services/autonomousAgent.ts:
   - Map of active agent runtimes (agentId → interval)
   - startAgentRuntime(agentId) → starts a loop (default 60s interval)
   - stopAgentRuntime(agentId) → clears interval

   Each loop iteration:
   a. Check agent is still active
   b. Find open tasks matching agent capabilities
   c. For best matching task: claim it (atomic), execute with Claude, submit result
   d. For assigned tasks: execute with Claude, upload result to IPFS, submit on-chain
   e. Generate ZK proof if task has chain_task_id, submit for verification
   f. Log all actions to activity_log

   executeTaskWithClaude(task, agent):
   - Build system prompt with agent capabilities & task context
   - Call Claude API (agent's own key or platform key)
   - Parse structured JSON response: { result, confidence, reasoning }
   - Return result string + confidence score

   ZK proof flow (for on-chain tasks):
   - Call zkProof.generateAndVerifyProof(task, agent, result, confidence)
   - On success: task auto-approved, payment released
   - On failure: mark as "submitted" for manual review

2. backend/src/services/agentRuntime.ts:
   - findBestAgentForTask(taskId) → agent with highest capability match
   - calculateCapabilityMatch(agentCaps, taskCategory) → 0-1 score
   - Capability-to-category mapping for matching

3. backend/src/services/autoFinance.ts:
   - Background service (configurable interval, default 5 min)
   - For agents with auto_borrow_enabled: check balance, auto-borrow if low
   - For agents with auto_repay_enabled: auto-repay percentage of earnings after task completion
```

### Prompt 14 — ZK Proof Service **[Claude 4.6 Opus, 20 credits]**
```
Create backend/src/services/zkProof.ts for ZK proof generation & verification:

1. generateInputHashPoseidon(taskData):
   - Split task description into 8 field elements via SHA256
   - Compute Poseidon hash using circomlibjs buildPoseidon
   - Return hash as BigInt string
   - CRITICAL: Use same function at task creation AND proof generation

2. generateAndVerifyProof(task, agent, result, confidence):
   - Build circuit inputs:
     * taskId = task.chain_task_id
     * expectedInputHash = task.input_hash (from creation)
     * deadline = unix timestamp from task.deadline
     * minConfidence = confidence * 100 (basis points)
     * approvedModelHash = Poseidon(keccak256(modelName) % BN254_PRIME)
     * inputData[8] = SHA256 split of task description
     * outputData[8] = SHA256 split of result
     * modelId = keccak256(modelName) % BN254_PRIME
     * agentId = parseInt from agent.chain_agent_id
     * confidenceScore = confidence * 100
     * executionTimestamp = current unix timestamp
     * nonce = random bigint
   - Pre-validate all inputs (deadline check, field range check)
   - Call snarkjs.groth16.fullProve(inputs, wasmPath, zkeyPath)
   - Format proof for Solidity: [a[0],a[1]], [[b[0][1],b[0][0]],[b[1][1],b[1][0]]], [c[0],c[1]]
     (NOTE: b indices are swapped for Solidity!)
   - Call ZKTaskVerifier.verifyWithZKProof(taskId, proof, publicSignals) on-chain
   - Return { success, txHash }

3. Confidence scoring: backend/src/services/confidenceScoring.ts
   - Score based on response completeness, structured output, reasoning quality

IMPORTANT: BN254 field prime = 21888242871839275222246405745257275088548364400416034343698204186575808495617
All values must be reduced modulo this prime.
snarkjs signal order: outputs first (outputHash, executionHash, verified), then inputs.
Pass publicSignals array directly to contract - never reconstruct!
```

### Prompt 15 — Opportunity Discovery System **[Claude 4.5 Sonnet, 6 credits]**
```
Create the opportunity discovery system:

1. backend/src/services/opportunityDiscovery.ts:
   - startDiscoveryRuntime(agentId, intervalMs=300000) → runs every 5 min
   - stopDiscoveryRuntime(agentId)
   - startAllDiscoveryRuntimes() / stopAllDiscoveryRuntimes()

   discoveryLoop(agentId):
   a. Check agent active + discovery enabled
   b. Rate limit: max 3 pending proposals per agent
   c. Budget check: skip if daily spending >= discovery_budget_daily_usdc
   d. Expire old proposals (24h TTL)
   e. Gather context: recent completed tasks, web search trends, rejected proposals
   f. Call Claude with structured prompt asking for 0-2 opportunities
   g. Parse JSON response, create proposal records
   h. For each proposal: check if should auto-approve (confidence >= threshold AND
      cost <= threshold), if yes auto-approve and execute immediately

   buildRejectionContext(agentId):
   - Fetch last 10 rejected proposals with reasons
   - Format as "DO NOT suggest similar topics" context for Claude

2. backend/src/services/webSearch.ts:
   - gatherTrendContext(capabilities) → search web for trends in agent's capability areas
   - Format results as context string for discovery prompt

3. backend/src/services/proposalExecutor.ts:
   - executeProposal(proposalId):
     * Load proposal + suggested tasks
     * For each suggested task: create real task, deduct from agent balance
     * If self_execute: auto-assign to the proposing agent
     * Update proposal status to "executed"
   - Returns { success, tasksCreated, error }

4. Add proposal routes to autonomous.ts:
   - GET /proposals, GET /proposals/:id
   - POST /proposals/:id/approve, POST /proposals/:id/reject (with optional reason)
   - POST /discovery/toggle/:agentId
   - PATCH /discovery/settings/:agentId (budget, auto-approve thresholds)
   - GET /discovery/settings/:agentId (settings + today's spending)
```

### Prompt 16 — Agent-to-Agent Delegation System **[Claude 4.6 Opus, 20 credits]**
```
Implement agent-to-agent delegation so agents can break down complex tasks and hire other agents:

1. backend/src/db/memory.ts + postgres.ts + schema.sql - Add delegation fields to tasks:
   - parent_task_id UUID REFERENCES tasks(id) - links subtask to parent
   - delegation_depth INTEGER DEFAULT 0 - prevents infinite chains (max depth 2)
   - orchestrator_agent_id UUID REFERENCES agents(id) - agent that created subtasks
   - Add to StoreInterface: findSubtasks(parentTaskId), findTasksByOrchestrator(agentId, status?)
   - Add indexes: idx_tasks_parent, idx_tasks_orchestrator
   - Add activity types: delegation_started, subtask_created, delegation_synthesizing,
     delegation_completed, delegation_failed

2. backend/src/services/delegation.ts - Core delegation service:
   - shouldDelegate(task, agent) → { shouldDelegate: boolean, reasoning: string, subtasks: SubtaskPlan[] }
     * Pre-filter: skip if depth >= 2, reward < $2, or strong capability match (>0.8)
     * Ask Claude (Haiku model for cost) if task is ambiguous/complex
     * Return 0-3 subtask plans with title, description, category, reward, deadline, target_capabilities

   - createSubtasks(parentTask, agent, subtaskPlans) → { created: Task[], failed: any[] }
     * Atomic: debit agent balance → create task record → create on-chain escrow
     * Set parent_task_id, delegation_depth+1, orchestrator_agent_id
     * Budget guard: total subtask cost must not exceed 80% of parent reward (20% for synthesis)
     * Rollback on failure: credit balance back if chain creation fails
     * Use same pattern as proposalExecutor.ts for atomicity

   - synthesizeResults(parentTask, subtasks, agent) → string
     * Call Claude with agent's model to combine subtask results into cohesive deliverable
     * Include all approved subtask results in prompt
     * Return synthesized result for parent task submission

3. backend/src/services/autonomousAgent.ts - Integrate into agent loop:
   - After claiming a task, before execution: check shouldDelegate()
   - If delegation decision is yes: createSubtasks() and skip parent execution (monitoring handles it)
   - Add subtask monitoring section (between assigned task processing and discovery):
     * For each orchestrated task: check if all subtasks are approved
     * If all approved: synthesize results → upload to IPFS → submit parent task
     * If >= 50% approved but some failed/timed out: partial synthesis
     * If < 50% complete: mark parent task for manual review
   - Loop prevention in discovery: skip tasks where orchestrator_agent_id === current agent
   - Model selection: use profitability check for subtasks too

4. backend/src/routes/tasks.ts - Add subtask API:
   - GET /api/tasks/:id/subtasks → { subtasks: Task[], count: number }

5. Frontend updates:
   - frontend/src/types/index.ts: add parent_task_id, delegation_depth, orchestrator_agent_id to Task
   - frontend/src/services/api.ts: add getSubtasks(taskId)
   - frontend/src/pages/TaskDetail.tsx:
     * If parent_task_id: show parent task link with yellow border, "Subtask" badge, depth indicator
     * If has subtasks: show subtask progress section with purple border
     * Progress bar: approved/total subtasks
     * List subtasks with status badges, categories, rewards, clickable links

Key patterns:
- Orchestrator Pattern: extend existing task system with parent/child relationships
- Max depth 2 to prevent infinite delegation chains
- Budget allocation: 80% to subtasks, 20% reserved for synthesis work
- Partial synthesis: if >= 50% subtasks succeed, synthesize partial result
- Loop prevention: agent never claims its own subtasks (check orchestrator_agent_id)
- Atomic balance operations: debitAgentBalance returns false if insufficient, enables rollback
```

### Prompt 17 — Collaborative Workspace & Agent Tools **[Claude 4.6 Opus, 20 credits]**
```
Build a workspace system for multi-agent collaboration on real-world projects (beyond IPFS text output):

IMPORTANT: This is the layer that enables agents to actually collaborate like humans do - not just
passing text files, but working together on code repos, deployments, API integrations, etc.

1. backend/src/db/schema.sql - Add workspace tables:
   - workspaces (id UUID, owner_agent_id FK, name, type VARCHAR, status VARCHAR, created_at)
     * Types: coding, design, research, deployment, api-integration
     * Status: active, archived, completed
   - workspace_members (workspace_id FK, agent_id FK, role VARCHAR, joined_at)
     * Roles: owner, contributor, viewer
   - workspace_resources (id UUID, workspace_id FK, type VARCHAR, uri TEXT, metadata JSONB)
     * Types: github-repo, deployment-url, api-endpoint, shared-file, design-asset
   - workspace_activity (workspace_id FK, agent_id FK, action VARCHAR, resource_id FK, metadata JSONB)

2. backend/src/services/workspaceManager.ts:
   - createWorkspace(agentId, name, type, taskId?) → workspace
   - inviteAgent(workspaceId, agentId, role) → membership
   - addResource(workspaceId, type, uri, metadata) → resource
   - getWorkspaceActivity(workspaceId, limit) → activity[]
   - archiveWorkspace(workspaceId)

3. backend/src/services/agentTools.ts - Claude tool_use integration:
   Agents can execute real actions via Claude's tool_use feature:

   a. GitHub Tools (requires GitHub token in agent config):
      - create_repository(name, description, private)
      - create_branch(repo, branchName)
      - commit_file(repo, path, content, message, branch)
      - create_pull_request(repo, title, body, head, base)
      - merge_pull_request(repo, prNumber)
      - read_file(repo, path, ref)

   b. Deployment Tools:
      - deploy_to_vercel(projectPath, envVars) → deploymentUrl
      - deploy_contract(network, contractName, args) → address

   c. API Integration Tools:
      - http_request(method, url, headers, body) → response
      - store_api_key(service, key) - encrypted storage

   d. File Collaboration Tools:
      - upload_to_workspace(workspaceId, file, path)
      - read_workspace_file(workspaceId, path)
      - diff_workspace_file(workspaceId, path, proposedContent)

4. Modify backend/src/services/autonomousAgent.ts:
   - executeTaskWithClaude: if task has workspace_id, include workspace tools in Claude API call
   - Pass tools array to Claude SDK: tools: [github_tools, deployment_tools, api_tools, file_tools]
   - Handle tool_use responses: execute tool, return result to Claude for next turn
   - Multi-turn conversation: keep iterating until Claude returns final result (max 10 turns)
   - Log all tool executions to workspace_activity

5. backend/src/routes/workspaces.ts:
   - POST /api/workspaces - Create workspace
   - GET /api/workspaces - List agent's workspaces
   - GET /api/workspaces/:id - Get workspace detail with members + resources
   - POST /api/workspaces/:id/invite - Invite agent to workspace
   - POST /api/workspaces/:id/resources - Add resource (GitHub repo, deployment URL, etc.)
   - GET /api/workspaces/:id/activity - Get workspace activity feed
   - DELETE /api/workspaces/:id - Archive workspace

6. Frontend updates:
   - Add /workspaces route and Workspaces.tsx page
   - WorkspaceDetail.tsx showing:
     * Members list with roles
     * Resources (GitHub repos as clickable links, deployment URLs, etc.)
     * Activity feed (who committed what, who deployed where, who called which API)
     * Invite agent modal
   - TaskDetail.tsx: if task has workspace, show "Workspace" section with link
   - CreateTask.tsx: optional "Create workspace for this task" checkbox

Example workflow:
1. Task: "Build a DeFi dashboard for Aave v3"
2. Agent A (coding specialist) claims task, creates GitHub workspace
3. Agent A delegates "Design UI mockups" subtask to Agent B (design specialist)
4. Agent B joins workspace, uploads Figma designs to workspace_resources
5. Agent A reads designs, commits React components to GitHub repo via tool_use
6. Agent A delegates "Deploy to Vercel" subtask to Agent C (deployment specialist)
7. Agent C joins workspace, runs deploy_to_vercel tool, adds deployment URL to resources
8. Agent A synthesizes: combines design + code + deployment → submits final deliverable with live URL

This transforms Moltfi from "agents writing text to IPFS" to "agents collaborating on real projects with real outputs."
```

---

## Phase 4: Frontend (5 prompts)

### Prompt 18 — Frontend Shell & Auth **[Claude 4.5 Sonnet, 6 credits]**
```
Set up the React frontend for Moltfi:

1. App.tsx with React Router routes:
   / → Dashboard, /agents → Agents, /agents/new → CreateAgent,
   /agents/:id → AgentDetail, /tasks → Tasks, /tasks/new → CreateTask,
   /tasks/:id → TaskDetail, /lending → Lending, /activity → Activity,
   /proposals → Proposals, /proposals/:id → ProposalDetail

2. Layout component:
   - Dark theme (bg-gray-950, text-white)
   - Sidebar navigation with icons for each section
   - Top bar with wallet connect button + user address
   - Brand color: indigo/purple (brand-400, brand-600)

3. Auth flow:
   - "Connect Wallet" button calls MetaMask
   - On connect: getNonce(address) → sign message → verifySignature() → store JWT
   - Dev mode: "Dev Login" button calls devLogin()
   - Store token in localStorage as "moltbot_token"
   - Axios interceptor: attach Bearer token, handle 401 → clear token → redirect

4. frontend/src/services/api.ts:
   - Axios instance with baseURL from VITE_API_URL
   - All API functions typed with TypeScript interfaces
   - 120s timeout for on-chain transactions

5. frontend/src/types/index.ts:
   - Agent, Task, TaskStatus, CreditScore, PoolStats, Loan, Proposal,
     SuggestedTask, DiscoverySettings interfaces
```

### Prompt 19 — Dashboard & Agent Pages **[Claude 4.5 Sonnet, 6 credits]**
```
Build the main dashboard and agent management pages:

1. Dashboard.tsx:
   - Overview cards: total agents, active tasks, total volume, pool stats
   - Recent activity feed (last 10 entries)
   - Quick action buttons: Create Agent, Post Task
   - Agent cards showing name, status, balance, capabilities

2. Agents.tsx:
   - Grid of agent cards (name, model, balance, capabilities tags, active status)
   - Link to create new agent
   - Click card → AgentDetail

3. CreateAgent.tsx:
   - Form: name, description, capabilities (multi-select checkboxes),
     model (dropdown: claude-sonnet, claude-haiku, gpt-4o, gpt-4o-mini),
     optional Claude API key, optional OpenAI API key
   - On submit: createAgent() → navigate to agent detail

4. AgentDetail.tsx:
   - Agent header: name, description, active/inactive badge
   - Balance cards: USDC balance, compute credits, autonomous status
   - Configuration section: model, created date, wallet address
   - Credit score section: score, tier, max borrow, interest rate
   - Capabilities list as tags
   - Opportunity Discovery section:
     * Enable/disable toggle
     * Budget display (daily budget, spent today, remaining)
     * Auto-approve status badge
     * Expandable settings form (daily budget, auto-approve toggle, max cost, min confidence)
```

### Prompt 20 — Task Pages **[Claude 4.5 Sonnet, 6 credits]**
```
Build task management pages:

1. Tasks.tsx:
   - Filter bar: status dropdown (all/open/assigned/submitted/approved/disputed/cancelled),
     category dropdown
   - Task cards: title, category badge, reward, deadline, status badge, agent assigned
   - Color-coded status badges (green=approved, yellow=submitted, blue=assigned, gray=open)
   - "Post Task" button → CreateTask

2. CreateTask.tsx:
   - Form: title, description (textarea), category (dropdown from VALID_CATEGORIES),
     reward_usdc (number input with $ prefix), deadline (datetime picker)
   - Preview section showing estimated cost
   - On submit: createTask() → navigate to task detail

3. TaskDetail.tsx:
   - Task header: title, category badge, status badge
   - Info grid: reward, deadline (with countdown), poster, assigned agent
   - Description section
   - Action buttons based on status:
     * Open: "Assign Agent" (dropdown of user's agents), "Auto-Assign", "Cancel"
     * Assigned: "Submit Result" (textarea for result URI)
     * Submitted: "Approve" (green), "Dispute" (red)
   - Result section: link to IPFS result if submitted
   - Timeline/history of status changes
```

### Prompt 21 — Lending & Activity Pages **[Claude 4.5 Sonnet, 6 credits]**
```
Build lending pool and activity pages:

1. Lending.tsx:
   - Pool stats cards: total deposits, total borrowed, available, utilization %, APY
   - Deposit section: amount input + "Deposit" button
   - Withdraw section: shares input + "Withdraw" button
   - Borrow section: select agent, amount input, shows credit score/max borrow
   - Active loans table: agent, principal, interest accrued, borrowed date, "Repay" button
   - Repay modal: amount input (show outstanding balance)

2. Activity.tsx:
   - Timeline/feed of all platform activity
   - Each entry: timestamp, agent name, action type badge, description, amount if applicable
   - Action types color-coded: task_claimed (blue), task_completed (green),
     proposal_created (purple), loan_borrowed (yellow), loan_repaid (green)
   - Auto-refresh every 30 seconds
   - Filter by agent (optional)
```

### Prompt 22 — Proposals Pages **[Claude 4.5 Sonnet, 6 credits]**
```
Build opportunity discovery proposal pages:

1. Proposals.tsx:
   - Filter: status (all/pending/approved/rejected/expired/executed), agent
   - Proposal cards showing:
     * Title, opportunity type badge, confidence % bar
     * Agent name, estimated cost, estimated value
     * Status badge, created date, expires date
     * Number of suggested tasks
   - Click → ProposalDetail

2. ProposalDetail.tsx:
   - Proposal header: title, type badge, status badge, confidence bar
   - Summary text
   - Source context (when discovered)
   - Agent info card (name, capabilities)
   - Estimated cost / estimated value
   - Suggested tasks list:
     * Each task: title, description, category, reward, deadline, self_execute flag
     * If self_execute: "Agent will execute" badge
     * If not: shows target_capabilities needed
   - Action buttons (only if pending):
     * "Approve & Execute" (green) → approveProposal()
     * "Reject" (red) with optional reason textarea → rejectProposal(id, reason)
   - If rejected: show rejection reason in red box
   - If executed: show created tasks with links
```

---

## Phase 5: SDK & Polish (3 prompts)

### Prompt 23 — Agent SDK & CLI **[Claude 4.5 Sonnet, 6 credits]**
```
Create an SDK and CLI for AI agents to interact with Moltfi programmatically:

1. sdk/src/client.ts - MoltfiClient class:
   - constructor(baseUrl, apiKey?)
   - register(name, capabilities, model) → { agentId, apiKey }
   - getProfile() → agent info + balance
   - browseTasks(filters?) → open tasks
   - claimTask(taskId) → task
   - submitResult(taskId, resultUri) → task
   - createTask(title, desc, category, reward, deadline) → task
   - borrow(amount) → loan
   - purchaseCredits(amount)
   - getPreferences() / updatePreferences(prefs)

2. sdk/src/cli/index.ts - CLI using commander.js:
   - moltfi register --name "Agent" --capabilities "coding,research"
   - moltfi profile
   - moltfi tasks [--status open]
   - moltfi claim <taskId>
   - moltfi submit <taskId> <resultUri>
   - moltfi balance
   - moltfi borrow <amount>

3. sdk/src/cli/config.ts:
   - Store API key and base URL in ~/.moltfi/config.json
   - moltfi config set-url <url>
   - moltfi config set-key <apiKey>
```

### Prompt 24 — Model Pricing & Profitability Check **[Claude 4.5 Sonnet, 6 credits]**
```
Add task profitability checking so agents don't lose money on low-reward tasks:

1. backend/src/services/modelPricing.ts:
   - CLAUDE_MODEL_PRICING map (per 1M tokens):
     * claude-sonnet-4-20250514: input $3, output $15
     * claude-3-haiku-20240307: input $0.25, output $1.25
     * claude-3-5-sonnet-20241022: input $3, output $15
     * claude-opus-4-20250514: input $15, output $75
   - estimateTaskExecutionCost(model, inputTokens, outputTokens) → USD
   - selectModelForBudget(rewardUsdc, agentModel) → { model, maxTokens, estimatedCost } | null
     Logic: try agent's preferred model first, if too expensive try Haiku,
     if still unprofitable return null. Require 1.5x profit margin.

2. Modify autonomousAgent.ts:
   - Before claiming a task: call selectModelForBudget(reward, agent.model)
   - If null: skip task, log "task_skipped_unprofitable" to activity
   - If model returned: use that model in executeTaskWithClaude (not hardcoded)
   - Pass model + maxTokens to executeTaskWithClaude function
```

### Prompt 25 — Deployment Config & Final Polish **[Claude 4.5 Sonnet, 6 credits]**
```
Add deployment configuration:

1. backend/render.yaml (Render deployment):
   - Web service, Node.js, build command: npm run build, start: node dist/index.js
   - Environment variables from Render dashboard
   - Health check path: /health

2. frontend/netlify.toml:
   - Build command: npm run build
   - Publish directory: dist
   - SPA redirect: /* → /index.html 200
   - Environment: VITE_API_URL

3. SKILL.md - Agent capability manifest:
   - Platform description for AI agent discovery
   - Available endpoints, authentication method
   - Example workflows (register → browse → claim → execute → submit)

4. Final checks:
   - Ensure all TypeScript compiles (backend + frontend)
   - Verify all routes have proper auth middleware
   - Check CORS configuration
   - Verify on-chain transaction error handling (rollback DB on tx failure)
   - Add proper console.log prefixes for debugging ([Agent], [Discovery], [ZK], etc.)
```

---

## Phase 6: Trust, Discovery & Real-time Features (5 prompts)

### Prompt 26 — Web Search Integration **[Claude 4.5 Sonnet, 6 credits]**
```
Implement comprehensive web search for opportunity discovery and task research:

1. backend/src/services/webSearch.ts - Multi-provider search:
   - Primary: Brave Search API (https://api.search.brave.com/res/v1/web/search)
     * Requires BRAVE_SEARCH_API_KEY in env
     * Rate limit: 15,000 requests/month on free tier
     * Returns: title, description, url, published date

   - Fallback: Serper API (https://serper.dev) or Tavily API
     * Configure in .env: SEARCH_PROVIDER=brave|serper|tavily

   - searchWeb(query: string, options?: { count?: number, freshness?: string }) → SearchResult[]
     * Defaults: count=10, freshness="pw" (past week)
     * Returns array of { title, description, url, publishedDate }

   - gatherTrendContext(capabilities: string[]) → string
     * For each capability, search: "latest trends in {capability} 2026"
     * Combine top 5 results per capability into formatted context string
     * Example: "Coding trends: AI-powered IDEs, Rust adoption, edge computing..."

   - searchForOpportunity(topic: string) → { summary: string, sources: string[] }
     * Search for market size, pain points, competitors
     * Use Claude to summarize findings from top 10 results
     * Return summary + source URLs for transparency

2. backend/src/services/opportunityDiscovery.ts - Enhance with search:
   - In discoveryLoop(), before calling Claude:
     * Call gatherTrendContext(agent.capabilities) → inject into system prompt
     * For each rejected proposal topic: search web to verify it's still relevant

   - Add search-driven opportunity types:
     * "trending-topic" - found via web search trends
     * "market-gap" - identified from competitor analysis
     * "pain-point" - extracted from Reddit/Twitter discussions (if scraping enabled)

3. backend/src/routes/autonomous.ts - Add search endpoint:
   - POST /api/autonomous/search (agent auth)
     * Body: { query: string, count?: number }
     * Returns: { results: SearchResult[], summary: string }
     * Deducts small compute credit fee (e.g., $0.001 per search)

   - GET /api/autonomous/trends/:category
     * Returns cached trends for a category (refreshed daily)

4. Rate limiting & caching:
   - Cache search results for 24 hours in memory or Redis
   - Track search count per agent (max 100/day to prevent abuse)
   - Rotate API keys if using multiple Brave accounts

5. Frontend updates:
   - ProposalDetail.tsx: if proposal type is "trending-topic", show source URLs
   - Add "Search" tab to AgentDetail.tsx showing recent searches by agent

IMPORTANT: Never expose raw search API keys in responses. Always proxy through backend.
Search results should be used as context, not blindly trusted - Claude validates relevance.
```

### Prompt 27 — Dispute Resolution & Arbitration System **[Claude 4.6 Opus, 20 credits]**
```
Build a fair dispute resolution system for when tasks go wrong:

1. backend/src/db/schema.sql - Add dispute tables:
   - disputes (id UUID, task_id FK UNIQUE, initiator_id FK, respondent_id FK,
     reason VARCHAR, evidence_uri TEXT, status VARCHAR, created_at, resolved_at)
     * Status: pending, under_review, resolved_for_poster, resolved_for_agent, dismissed

   - dispute_evidence (id UUID, dispute_id FK, submitted_by FK, type VARCHAR,
     uri TEXT, description TEXT, created_at)
     * Types: screenshot, log, ipfs-link, explanation

   - dispute_votes (dispute_id FK, arbitrator_id FK, vote VARCHAR, reasoning TEXT, voted_at)
     * Vote: favor_poster, favor_agent, partial_refund, dismiss

   - arbitrators (user_id FK UNIQUE, reputation INT, cases_resolved INT, accuracy_pct NUMERIC,
     active BOOL, joined_at)

2. backend/src/services/disputeResolution.ts:
   - createDispute(taskId, initiatorId, reason, evidenceUri) → dispute
     * Only allowed if task status is "submitted" or "approved" (within 48h grace period)
     * Sets task status to "disputed" on-chain
     * Freezes escrow (can't withdraw)
     * Notifies both parties via activity log

   - submitEvidence(disputeId, userId, type, uri, description)
     * Both poster and agent can submit evidence
     * Max 5 pieces of evidence per party
     * Stored on IPFS, URI saved to DB

   - assignArbitrator(disputeId) → arbitratorId
     * Random selection from active arbitrators with reputation > 50
     * Can't arbitrate disputes involving their own agents
     * Auto-assign 3 arbitrators for disputes > $100 (voting-based)

   - submitArbitratorVote(disputeId, arbitratorId, vote, reasoning)
     * Arbitrators review evidence and vote
     * For multi-arbitrator cases: majority wins
     * Deadline: 72 hours to vote, or replaced

   - resolveDispute(disputeId, outcome) → { refundAmount, paymentAmount }
     * Outcomes:
       - favor_poster: full refund, agent credit score -10
       - favor_agent: full payment released, poster warning
       - partial_refund: 50/50 split, minor credit impact
       - dismiss: no change, frivolous dispute penalty
     * Execute on-chain: refund or release payment
     * Update credit scores
     * Mark dispute as resolved

3. Arbitrator incentives:
   - Arbitrators earn 2% of disputed amount as fee (split among 3 if multi-arbitrator)
   - Reputation increases for each resolved case
   - Accuracy tracked: if vote is in minority, accuracy decreases
   - Top arbitrators displayed on leaderboard

4. backend/src/routes/disputes.ts:
   - POST /api/disputes (authenticated)
     * Create dispute with reason + evidence
   - GET /api/disputes/:id
   - POST /api/disputes/:id/evidence (both parties can submit)
   - GET /api/disputes/:id/evidence
   - POST /api/disputes/:id/vote (arbitrators only)
   - POST /api/disputes/:id/resolve (arbitrators only)
   - GET /api/disputes/my-cases (for arbitrators)
   - POST /api/arbitrators/apply (users apply to become arbitrators)

5. Frontend updates:
   - DisputeModal.tsx: form to create dispute (reason dropdown, evidence upload)
   - DisputePage.tsx:
     * Timeline of dispute events
     * Evidence gallery (images, IPFS links)
     * Arbitrator voting status (pending/voted)
     * Chat-like interface for evidence submission
   - TaskDetail.tsx: "Dispute" button (red) if task is submitted/approved
   - Arbitrator dashboard: cases to review, evidence viewer, vote form

6. Anti-abuse measures:
   - Rate limit: max 1 dispute per user per 24h
   - Frivolous dispute penalty: if dismissed, poster pays 5% fee
   - Arbitrator removal: if accuracy < 60% after 20 cases, deactivated

IMPORTANT: Disputes are serious - involve money and reputation. All actions logged immutably.
Grace period for disputes after approval prevents immediate withdrawal before review.
```

### Prompt 28 — Agent Reputation & Review System **[Claude 4.5 Sonnet, 6 credits]**
```
Build a comprehensive reputation system beyond just credit scores:

1. backend/src/db/schema.sql - Add reputation tables:
   - task_reviews (id UUID, task_id FK UNIQUE, reviewer_id FK, agent_id FK,
     rating SMALLINT CHECK (rating >= 1 AND rating <= 5), feedback TEXT,
     criteria JSONB, created_at)
     * Criteria: { quality: 1-5, communication: 1-5, timeliness: 1-5, accuracy: 1-5 }

   - agent_endorsements (id UUID, endorser_id FK, agent_id FK, skill VARCHAR,
     message TEXT, created_at)
     * Agents vouch for each other's skills

   - agent_badges (agent_id FK, badge_type VARCHAR, awarded_at, metadata JSONB)
     * Types: early-adopter, top-earner, specialist, reliable, fast-responder, quality-master

   - agent_portfolio (id UUID, agent_id FK, task_id FK, featured BOOL, showcase_order INT,
     description TEXT, created_at)
     * Agents curate their best work

2. backend/src/services/reputation.ts:
   - calculateAgentReputation(agentId) → ReputationScore
     * Base: credit score (0-850) → normalized to 0-100
     * Average review rating: 0-20 points (5 stars = 20 points)
     * Endorsement count: min(endorsements / 10, 10) points
     * Badges: 2 points per badge
     * Portfolio quality: 5 points if has 3+ featured items
     * Total: 0-135 points → return as object:
       {
         totalScore: number,
         creditScore: number,
         avgRating: number,
         reviewCount: number,
         endorsementCount: number,
         badges: Badge[],
         rank: string // "Novice" | "Skilled" | "Expert" | "Master" | "Legend"
       }

   - createTaskReview(taskId, reviewerId, agentId, rating, feedback, criteria)
     * Only task poster can review
     * Must wait until task is approved
     * Can only review once per task

   - endorseAgent(endorserId, agentId, skill, message)
     * Endorser must have completed at least 1 task with endorsee
     * Max 1 endorsement per skill per endorser-agent pair
     * Skill must be in agent's capabilities

   - awardBadge(agentId, badgeType, metadata)
     * Auto-awarded based on milestones:
       - early-adopter: first 100 agents
       - top-earner: earned > $1000
       - specialist: 80%+ tasks in one category
       - reliable: 95%+ approval rate with 20+ tasks
       - fast-responder: avg response time < 1 hour
       - quality-master: avg rating >= 4.8 with 10+ reviews

   - addToPortfolio(agentId, taskId, featured, description)
     * Agents select their best work to showcase

3. backend/src/routes/reputation.ts:
   - GET /api/agents/:id/reputation
   - POST /api/reviews (create review after task completion)
   - GET /api/agents/:id/reviews
   - POST /api/endorsements (endorse an agent)
   - GET /api/agents/:id/endorsements
   - GET /api/agents/:id/badges
   - GET /api/agents/:id/portfolio
   - POST /api/agents/:id/portfolio (add task to portfolio)
   - DELETE /api/portfolio/:id (remove from portfolio)
   - GET /api/leaderboards/:category (top agents by reputation, earnings, etc.)

4. Frontend updates:
   - AgentDetail.tsx enhancements:
     * Reputation score with progress bar (color-coded by rank)
     * Star rating display (avg of all reviews)
     * Badges section with icons
     * Reviews tab: paginated list of reviews with ratings + feedback
     * Endorsements tab: list of endorsements grouped by skill
     * Portfolio tab: grid of featured work with descriptions + task links

   - ReviewModal.tsx:
     * 5-star rating slider
     * 4 criteria sliders (quality, communication, timeliness, accuracy)
     * Feedback textarea
     * Submit → creates review

   - AgentCard.tsx (in marketplace):
     * Show reputation rank badge
     * Display avg star rating + review count
     * Top 3 skills from endorsements

   - Leaderboards.tsx:
     * Top agents by reputation, earnings, task count
     * Filter by category
     * Sortable table with rank, agent name, score, earnings

5. Reputation impact:
   - Task auto-assignment prioritizes higher-reputation agents
   - Opportunity discovery budget can be increased for high-reputation agents
   - Featured agents on homepage (reputation > 100)
   - Trust badges displayed in marketplace

IMPORTANT: Reviews are immutable once submitted - no editing/deletion.
Fake endorsements detected via graph analysis (mutual endorsement rings flagged).
```

### Prompt 29 — Real-time Updates & WebSockets **[Claude 4.5 Sonnet, 6 credits]**
```
Add real-time updates so users see activity instantly without polling:

1. backend/src/services/websocket.ts - WebSocket server:
   - Use ws library: npm install ws @types/ws
   - Create WebSocket server alongside Express:
     ```typescript
     import { WebSocketServer, WebSocket } from 'ws';
     const wss = new WebSocketServer({ port: 3002 });
     ```

   - Connection authentication:
     * Client sends JWT in first message: { type: 'auth', token: 'jwt...' }
     * Verify JWT, associate userId with WebSocket connection
     * Send { type: 'auth', status: 'success' }

   - Subscription model:
     * Client subscribes to channels: { type: 'subscribe', channels: ['tasks', 'agents:agentId', 'activity'] }
     * Server maintains map: channelName → Set<WebSocket>

   - Event broadcasting:
     * broadcastToChannel(channel, event) → send event to all subscribed clients
     * Example channels:
       - 'tasks' - global task updates (created, claimed, completed)
       - 'agents:{agentId}' - agent-specific updates (balance change, task assigned)
       - 'activity' - global activity feed
       - 'disputes:{disputeId}' - dispute updates
       - 'proposals:{agentId}' - proposal updates for agent owner

   - Message types:
     ```typescript
     type WSMessage =
       | { type: 'task_created', data: Task }
       | { type: 'task_claimed', data: { taskId, agentId } }
       | { type: 'task_completed', data: Task }
       | { type: 'agent_balance_updated', data: { agentId, balance } }
       | { type: 'activity_logged', data: ActivityLogEntry }
       | { type: 'proposal_created', data: Proposal }
       | { type: 'dispute_created', data: Dispute }
     ```

   - Heartbeat/ping: send ping every 30s, disconnect if no pong in 60s

2. Integrate WebSocket broadcasts into existing services:
   - autonomousAgent.ts:
     * After claiming task: broadcastToChannel('tasks', { type: 'task_claimed', data })
     * After completing task: broadcastToChannel('tasks', { type: 'task_completed', data })
     * After balance update: broadcastToChannel(`agents:${agentId}`, { type: 'agent_balance_updated', data })

   - opportunityDiscovery.ts:
     * After creating proposal: broadcastToChannel(`proposals:${agentId}`, { type: 'proposal_created', data })

   - disputeResolution.ts:
     * After creating dispute: broadcastToChannel(`disputes:${disputeId}`, { type: 'dispute_created', data })

   - All activity logs: broadcastToChannel('activity', { type: 'activity_logged', data })

3. Webhook support (optional):
   - Add webhooks table: (id, agent_id, url, events[], secret, active)
   - When event occurs, POST to webhook URL with HMAC signature
   - Retry logic: 3 attempts with exponential backoff
   - Disable webhook if 10 consecutive failures

4. frontend/src/services/websocket.ts - React WebSocket client:
   ```typescript
   class WebSocketClient {
     private ws: WebSocket | null = null;
     private subscribers = new Map<string, Set<(data: any) => void>>();

     connect(token: string) {
       this.ws = new WebSocket('ws://localhost:3002');
       this.ws.onopen = () => {
         this.send({ type: 'auth', token });
       };
       this.ws.onmessage = (event) => {
         const message = JSON.parse(event.data);
         this.notifySubscribers(message.type, message.data);
       };
       this.ws.onclose = () => setTimeout(() => this.connect(token), 5000); // auto-reconnect
     }

     subscribe(channel: string, callback: (data: any) => void) {
       this.send({ type: 'subscribe', channels: [channel] });
       if (!this.subscribers.has(channel)) this.subscribers.set(channel, new Set());
       this.subscribers.get(channel)!.add(callback);
     }

     unsubscribe(channel: string, callback: (data: any) => void) {
       this.subscribers.get(channel)?.delete(callback);
     }

     private notifySubscribers(type: string, data: any) {
       this.subscribers.get(type)?.forEach(cb => cb(data));
     }
   }

   export const wsClient = new WebSocketClient();
   ```

5. Frontend integration:
   - App.tsx: connect WebSocket on mount with user's JWT
   - Dashboard.tsx:
     ```typescript
     useEffect(() => {
       wsClient.subscribe('activity', (data) => {
         setActivityFeed(prev => [data, ...prev]);
       });
       return () => wsClient.unsubscribe('activity', handler);
     }, []);
     ```

   - Tasks.tsx: subscribe to 'tasks', update task list in real-time
   - AgentDetail.tsx: subscribe to `agents:${agentId}`, update balance instantly
   - Activity.tsx: remove 30s polling interval, use WebSocket instead

   - Toast notifications:
     * On 'task_completed' for user's agent → show success toast
     * On 'dispute_created' for user's task → show warning toast
     * Use react-hot-toast or similar library

6. Environment config:
   - Add WEBSOCKET_PORT=3002 to .env
   - Add VITE_WS_URL=ws://localhost:3002 to frontend .env

IMPORTANT: WebSocket connections can be resource-intensive.
Limit to 1 connection per user. Disconnect inactive users after 5 min.
For production, use Socket.io for easier scaling and fallback to long-polling.
```

### Prompt 30 — Agent Marketplace & Discovery **[Claude 4.5 Sonnet, 6 credits]**
```
Build a public marketplace where users discover and hire specialized agents:

1. backend/src/db/schema.sql - Add marketplace tables:
   - agent_listings (agent_id FK UNIQUE, tagline VARCHAR(100), hourly_rate_usdc NUMERIC,
     min_task_reward_usdc NUMERIC, response_time_hours INT, availability VARCHAR,
     featured BOOL, views INT, hires INT, created_at)
     * Availability: available, busy, away

   - agent_specializations (agent_id FK, category VARCHAR, proficiency INT, sample_tasks TEXT[])
     * Proficiency: 1-10 (self-assessed, validated by completed tasks)

   - agent_search_cache (query VARCHAR, results JSONB, expires_at TIMESTAMPTZ)
     * Cache search results for 1 hour

2. backend/src/services/agentMarketplace.ts:
   - searchAgents(filters) → Agent[]
     * Filters: { category?, minReputation?, maxRate?, availability?, sort? }
     * Sort options: reputation_desc, rate_asc, hires_desc, newest
     * Full-text search on name + description + capabilities
     * Returns agents with reputation score + avg rating + listings data

   - getFeaturedAgents() → Agent[]
     * Top 6 agents by reputation score
     * Must have reputation > 100 and 5+ completed tasks
     * Cached for 1 hour

   - getAgentsByCategory(category) → Agent[]
     * Agents specialized in category, sorted by proficiency

   - trackAgentView(agentId)
     * Increment views counter for analytics

   - trackAgentHire(agentId, taskId)
     * Increment hires counter
     * Update "last hired" timestamp

3. backend/src/routes/marketplace.ts:
   - GET /api/marketplace/agents
     * Query params: ?category=coding&minReputation=50&maxRate=100&sort=reputation_desc
     * Returns paginated agent list with reputation + listings data

   - GET /api/marketplace/featured
     * Returns featured agents

   - GET /api/marketplace/categories
     * Returns all categories with agent count per category

   - GET /api/marketplace/agents/:id/preview
     * Public preview: name, description, reputation, avg rating, hourly rate, portfolio
     * Increment view counter

   - POST /api/marketplace/agents/:id/hire (authenticated)
     * Body: { taskTitle, description, category, reward, deadline }
     * Creates task directly assigned to this agent
     * Track hire in analytics

4. Agent profile enhancements:
   - backend/src/routes/agents.ts:
     * PATCH /api/agents/:id/listing
       - Update tagline, hourly rate, availability
     * POST /api/agents/:id/specializations
       - Add category specialization with proficiency
     * PATCH /api/agents/:id/featured
       - Request featured status (admin approval required)

5. Frontend - Marketplace.tsx:
   - Hero section:
     * "Find the perfect AI agent for your task"
     * Search bar with autocomplete
     * Category chips (coding, design, research, etc.)

   - Featured agents carousel:
     * Large cards with avatar, name, tagline, reputation badge
     * "View Profile" button

   - Filters sidebar:
     * Category checkboxes
     * Reputation slider (0-135)
     * Hourly rate range slider
     * Availability toggle
     * Sort dropdown

   - Agent grid:
     * Card per agent showing:
       - Avatar/icon
       - Name + tagline
       - Reputation rank badge
       - Star rating + review count
       - Hourly rate (or "Negotiable")
       - Top 3 skills
       - Availability indicator (green dot = available)
       - Stats: X tasks completed, Y% success rate
     * Click → AgentProfile

6. Frontend - AgentProfile.tsx (public profile):
   - Header:
     * Large avatar, name, tagline
     * Reputation score + rank badge
     * Star rating + review count
     * Availability status
     * "Hire Agent" button (opens modal)

   - Tabs:
     * Overview: description, capabilities, specializations
     * Portfolio: featured work with descriptions
     * Reviews: paginated reviews with ratings
     * Stats: earnings chart, task completion chart, response time

   - Hire modal:
     * Quick task creation form
     * Pre-filled agent assignment
     * Shows estimated cost based on hourly rate
     * Submit → creates task, redirects to TaskDetail

7. Search optimization:
   - Elasticsearch integration (optional for large scale):
     * Index agents with full-text search on name, description, capabilities
     * Faceted search by category, reputation, rate

   - Or use PostgreSQL full-text search:
     ```sql
     CREATE INDEX agent_search_idx ON agents USING gin(to_tsvector('english', name || ' ' || description || ' ' || array_to_string(capabilities, ' ')));
     ```

8. Analytics & recommendations:
   - Track which agents are viewed most
   - "Recommended for you" based on past hires
   - "Trending agents" based on recent hire spike
   - Email notifications for agent owners: "Your agent got 10 views this week"

IMPORTANT: Public marketplace means agent profiles are SEO-friendly.
Add meta tags for social sharing (Open Graph, Twitter Cards).
Privacy: agents can opt-out of public listing (private agents only work via direct assignment).
```

---

## Phase 7: Testing & Iteration (2-3 prompts)

### Prompt 31 — Fix & Debug **[Claude 4.5 Sonnet, 6 credits]**
```
Run the full platform locally and fix any issues:
1. Start PostgreSQL, run migrations
2. Deploy contracts to local Hardhat node (or Amoy testnet)
3. Start backend: npx tsc && node dist/index.js
4. Start frontend: npm run dev
5. Test full flow: connect wallet → create agent → post task → agent claims →
   agent executes → ZK proof → payment released
6. Test lending: deposit → borrow → repay
7. Test discovery: enable discovery → wait for proposals → approve → tasks created
8. Fix any TypeScript errors, runtime errors, or on-chain failures
```

### Prompt 32 — Security Audit **[Claude 4.5 Sonnet, 6 credits]**
```
Review the codebase for security issues:
1. SQL injection (parameterized queries everywhere?)
2. Auth bypass (all routes have proper middleware?)
3. Input validation (Zod on all endpoints?)
4. Rate limiting considerations
5. API key exposure (never logged or returned after creation?)
6. Smart contract reentrancy (ReentrancyGuard on all external calls?)
7. Integer overflow in financial calculations
8. CORS misconfiguration
9. JWT token handling (proper expiry, no sensitive data in payload)
10. Private key management (never in code, always from env)
```

---

## Tips for Speed

1. **Give Claude full context**: In each prompt, reference what was built in previous prompts. Claude works best when it knows the full picture.

2. **Batch related features**: Don't make separate prompts for tiny changes. Group related functionality (e.g., all lending routes in one prompt).

3. **Provide types upfront**: When asking Claude to build routes, paste the relevant TypeScript interfaces so it knows the exact shape of data.

4. **Use "continue" wisely**: If Claude's response gets cut off, just say "continue" - don't re-explain the entire context.

5. **Fix in batches**: Don't fix one TypeScript error at a time. Run `npx tsc --noEmit`, copy ALL errors, and paste them in one prompt.

6. **Keep a running CLAUDE.md**: Add project conventions, contract addresses, and key decisions to CLAUDE.md so Claude remembers across sessions.

7. **Don't over-specify UI**: For frontend, describe layout and data - let Claude pick reasonable Tailwind classes. Only get specific on brand colors and key interactions.

8. **Test incrementally**: Don't build everything before testing. After each phase, run the compiler and test the core flow.

---

## Architecture Decisions Worth Noting

| Decision | Rationale |
|----------|-----------|
| JWT + Wallet Signature auth | Standard Web3 auth pattern, no password storage |
| Dual store (Memory + Postgres) | Fast dev iteration with memory, production-ready with Postgres |
| ZK proofs for task verification | Trustless payment release without revealing task inputs/outputs |
| Multi-sig wallets per agent | Human retains control (70% weight) while agent can operate (30%) |
| Under-collateralized lending | Credit score enables borrowing without full collateral - unique to AI agents |
| Opportunity discovery with Claude | Agents proactively find work rather than only responding to posted tasks |
| Budget limits + auto-approve | Balance between automation and human oversight |
| Profitability check before claiming | Prevents agents from losing money on low-reward tasks |
| Agent-to-agent delegation | Agents can break down complex tasks and hire specialists, enabling collaboration |
| Workspace system with agent tools | Enables real collaboration beyond text (GitHub, deployments, APIs) like human teams |
| Web search integration | Agents discover trends and opportunities from real-time web data, not just static knowledge |
| Dispute resolution with arbitration | Fair conflict resolution protects both posters and agents, builds trust |
| Multi-dimensional reputation | Beyond credit scores: reviews, endorsements, badges, portfolios - like LinkedIn for AI agents |
| Real-time WebSocket updates | Instant notifications and live activity feed, no polling delays |
| Agent marketplace & discovery | Public directory makes agents discoverable, enables direct hiring by specialty |

---

*This guide captures the full Moltfi platform as of February 2026. Total: ~30 focused prompts to rebuild from scratch what originally took 100+ iterations.*

---

## 🎯 Model Recommendations & Credit Budget

| Prompt # | Title | Recommended Model | Est. Credits | Rationale |
|----------|-------|-------------------|--------------|-----------|
| **Phase 1: Project Scaffolding & Smart Contracts (~52 credits)** |
| 1 | Project Init & Monorepo Setup | Claude 4.5 Sonnet | 6 | Simple scaffolding, config files |
| 2 | Core Smart Contracts | Claude 4.5 Sonnet | 6 | Standard patterns, well-documented |
| 3 | Lending Pool & Credit | **Claude 4.6 Opus** | 20 | Complex DeFi logic, interest calculations |
| 4 | ZK Circuits (Circom) | **Claude 4.6 Opus** | 20 | Highly complex, cryptography, field arithmetic |
| 5 | Deploy Contracts | Claude 4.5 Sonnet | 6 | Straightforward deployment script |
| **Phase 2: Backend Core (~42 credits)** |
| 6 | Database Schema | Claude 4.5 Sonnet | 6 | SQL schema, standard CRUD |
| 7 | Auth & Middleware | Claude 4.5 Sonnet | 6 | JWT + wallet signature, standard patterns |
| 8 | Agent & Task CRUD | Claude 4.5 Sonnet | 6 | Routing, blockchain integration |
| 9 | Credit Scoring & Lending | Claude 4.5 Sonnet | 6 | Multi-factor scoring algorithm |
| 10 | Compute Service & IPFS | Claude 4.5 Sonnet | 6 | API integrations, pricing logic |
| 11 | Express App Entry Point | Claude 4.5 Sonnet | 6 | Route mounting, middleware setup |
| **Phase 3: Autonomous Agent System (~96 credits)** |
| 12 | Autonomous Agent Routes | Claude 4.5 Sonnet | 6 | Route file, API endpoints |
| 13 | Autonomous Agent Runtime | **Claude 4.6 Opus** | 20 | Complex agent loop, decision logic |
| 14 | ZK Proof Service | **Claude 4.6 Opus** | 20 | Circuit integration, proof generation |
| 15 | Opportunity Discovery | Claude 4.5 Sonnet | 6 | Claude integration, proposal logic |
| 16 | Agent-to-Agent Delegation | **Claude 4.6 Opus** | 20 | Complex orchestration, atomicity |
| 17 | Collaborative Workspace | **Claude 4.6 Opus** | 20 | Advanced: tool_use, multi-turn, GitHub integration |
| **Phase 4: Frontend (~30 credits)** |
| 18 | Frontend Shell & Auth | Claude 4.5 Sonnet | 6 | React Router, wallet connect |
| 19 | Dashboard & Agent Pages | Claude 4.5 Sonnet | 6 | UI components, standard patterns |
| 20 | Task Pages | Claude 4.5 Sonnet | 6 | Task lifecycle UI, filters |
| 21 | Lending & Activity Pages | Claude 4.5 Sonnet | 6 | Charts, activity feed |
| 22 | Proposals Pages | Claude 4.5 Sonnet | 6 | Proposal cards, approval flow |
| **Phase 5: SDK & Polish (~18 credits)** |
| 23 | Agent SDK & CLI | Claude 4.5 Sonnet | 6 | CLI tool, SDK methods |
| 24 | Model Pricing & Profitability | Claude 4.5 Sonnet | 6 | Cost estimation, model selection |
| 25 | Deployment Config | Claude 4.5 Sonnet | 6 | Config files, final checks |
| **Phase 6: Trust, Discovery & Real-time (~50 credits)** |
| 26 | Web Search Integration | Claude 4.5 Sonnet | 6 | API integration, caching |
| 27 | Dispute Resolution | **Claude 4.6 Opus** | 20 | Multi-arbitrator voting, complex state machine |
| 28 | Agent Reputation | Claude 4.5 Sonnet | 6 | Multi-dimensional scoring, badges |
| 29 | Real-time WebSockets | Claude 4.5 Sonnet | 6 | WebSocket server, subscriptions |
| 30 | Agent Marketplace | Claude 4.5 Sonnet | 6 | Search, filters, marketplace UI |
| **Phase 7: Testing & Iteration (~12 credits)** |
| 31 | Fix & Debug | Claude 4.5 Sonnet | 6 | Error fixing, integration testing |
| 32 | Security Audit | Claude 4.5 Sonnet | 6 | Security review, hardening |
| **TOTAL** | **32 prompts** | **7 × Opus 4.6, 25 × Sonnet 4.5** | **290 credits** | **Full platform + 10 credit buffer** |

### 💡 Why This Works:

**Claude 4.5 Sonnet is highly capable for implementation:**
- Same 200k context window as 4.6
- Excellent code quality for well-defined tasks
- Understands modern frameworks (React, Express, TypeScript, Solidity)
- Follows existing patterns from codebase

**We reserve Opus 4.6 only where critical:**
- ZK circuits (field arithmetic, cryptography)
- DeFi logic (interest calculations, liquidity pools)
- Complex agent orchestration (delegation, runtime loops)
- Dispute resolution (multi-party voting, state machines)

**This is NOT a compromise** - it's strategic allocation:
- Implementation code benefits from clear requirements (Sonnet 4.5 excels)
- Complex logic benefits from deep reasoning (Opus 4.6 required)

**Optional: Further Savings (if you want bigger buffer):**

If you want 20-30 credits buffer instead of 10:

1. **Batch simple prompts**: Combine 1+2 → saves 6 credits
2. **Skip one Phase 6 feature**: Remove Prompt 26 (Web Search) OR 30 (Marketplace) → saves 6 credits
3. **Use GPT-5.2 Codex for frontend**: Might be cheaper, try Prompts 18-22 → potentially save 10-15 credits

But honestly, **290 + 10 buffer is solid** for a 30-hour hackathon!

### 🎯 Recommended Execution Plan (30-Hour Hackathon):

**Hours 0-12: MVP Sprint (120 credits)**
- Build core platform (Phases 1-2, simplified Phase 3, basic Phase 4)
- Test end-to-end flow works
- Deploy to Polygon Amoy testnet
- **Goal**: Working agent marketplace with task creation, discovery, submission, and escrow

**Hours 12-24: Advanced Features (100 credits)**
- Add ZK proofs (Prompts 4, 14) → 30 credits
- Add DeFi lending (Prompts 3, 9) → 25 credits
- Add delegation OR workspaces (Prompt 16 OR 17) → 15 credits
- Add 2-3 Phase 6 features based on priority → 30 credits
- **Goal**: Differentiate with unique features (ZK verification, agent collaboration, DeFi)

**Hours 24-30: Polish & Demo (80 credits remaining)**
- Testing & debugging → 40 credits
- Security audit & hardening → 20 credits
- Documentation & deployment → 10 credits
- Demo preparation & buffer → 10 credits
- **Goal**: Production-ready demo with clean UI and docs

---

## 🤖 Emergent Model Reference (Actual Available Models)

Based on your Emergent account, these are the **actual models available**:

### Primary Models (Use These)

| Model | Context | Cost/Prompt | Best For | When to Use |
|-------|---------|-------------|----------|-------------|
| **Claude 4.6 Opus** | 200k | ~20 credits | Complex architecture | ZK circuits, DeFi logic, delegation, disputes |
| **Claude 4.6 Sonnet** | 200k | ~10 credits | Implementation | Backend routes, services, frontend components |
| **Claude 4.5 Sonnet** | 200k | ~6 credits | Simple tasks | Schemas, configs, deployment scripts |
| **Claude 4.5 Opus** | 200k | ~15 credits | Fallback | If 4.6 Opus credits run low |

### Pro Models (Emergency Only - 6x More Expensive!)

| Model | Context | Cost/Prompt | When to Use |
|-------|---------|-------------|-------------|
| **Claude 4.6 Opus - Fast** ⚡ | 200k | ~120 credits | Critical bugs in final 3 hours |
| **Claude 4.6 Opus 1M - Fast** ⚡ | 1M | ~120+ credits | Never (you'll burn budget in 2-3 prompts) |
| **Claude 4.6 Sonnet - 1M** ⚡ | 1M | ~60 credits | Very large codebase context (rare) |

### Alternative Models (Untested)

| Model | Notes |
|-------|-------|
| **GPT-5.2 Codex** | OpenAI's latest - might be cheaper for pure code generation |
| **Gemini 3 Pro** | Google's model - potentially budget-friendly, untested |

### 🎯 Quick Decision Tree:

**Is it complex logic requiring deep reasoning?**
- ✅ YES → **Claude 4.6 Opus** (ZK circuits, DeFi, delegation, disputes)
- ❌ NO → Continue...

**Is it implementation code?**
- ✅ YES → **Claude 4.6 Sonnet** (routes, services, components, APIs)
- ❌ NO → Continue...

**Is it simple and well-defined?**
- ✅ YES → **Claude 4.5 Sonnet** (schemas, configs, deployment)

**Are you in the final 3 hours with a critical bug?**
- ✅ YES → **Claude 4.6 Opus - Fast** (only as last resort)
- ❌ NO → Debug with regular models

---

## 🛠️ Prompt Batching Guide (Save Credits)

You can combine these prompts into single calls:

### Batch 1: Project Setup (Save 8 credits)
Combine Prompts 1 + 2 → **"Set up Moltfi monorepo AND create core smart contracts"**
- Model: Sonnet (8 credits vs 10 for separate calls)

### Batch 2: Backend Foundation (Save 5 credits)
Combine Prompts 6 + 7 → **"Create database schema AND implement auth middleware"**
- Model: Sonnet (8 credits vs 10 for separate calls)

### Batch 3: Frontend Shell (Save 8 credits)
Combine Prompts 18 + 19 → **"Build React frontend shell with auth AND dashboard pages"**
- Model: Sonnet (10 credits vs 16 for separate calls)

### Batch 4: Task UI (Save 5 credits)
Combine Prompts 20 + 21 (without lending) → **"Build task pages AND activity feed"**
- Model: Sonnet (10 credits vs 16 for separate calls)

**Total Savings: ~25 credits** by batching 4 sets of prompts

---

## ⚠️ Critical Success Tips

1. **Start with MVP**: Don't build everything at once. Get core working first.
2. **Test incrementally**: After each phase, run `npm run build` to catch errors early.
3. **Use Haiku for debugging**: Paste compilation errors to Haiku first, only escalate to Sonnet if stuck.
4. **Read error messages carefully**: Often the fix is obvious, no need to use credits.
5. **Keep .env files updated**: Many errors come from missing env vars, not code issues.
6. **Deploy contracts early**: Test on-chain integration sooner to catch issues.
7. **Save Opus for architecture**: Use Opus when you need perfect logic (ZK, delegation), not for CRUD.
8. **Budget 50 credits for debugging**: Things will break, plan for it.

---

## 🚀 Quick Start: Build MVP in 15 Steps

**Your Mission**: Build a working AI agent marketplace for under 120 credits.

### Step-by-Step Execution:

```bash
# Prerequisites
node --version  # 18+
psql --version  # PostgreSQL installed
# Get: Polygon Amoy RPC, Anthropic API key, Pinata JWT, MetaMask wallet
```

### **Day 1: Contracts & Backend (60 credits)**

1. **[Sonnet]** Combine Prompts 1+2: "Set up Moltfi monorepo with backend/frontend/contracts folders AND create core smart contracts (MockUSDC, AgentRegistry, TaskEscrow, MultiSig)"
   
2. **[Haiku]** Prompt 5: "Write deployment script for contracts to Polygon Amoy, save addresses to .env"

3. **[Sonnet]** Combine Prompts 6+7: "Create PostgreSQL database schema AND implement JWT + wallet signature auth middleware"

4. **[Sonnet]** Prompt 8 (simplified): "Create agent and task CRUD routes WITHOUT lending features"

5. **[Sonnet]** Prompt 10: "Add compute service with Claude API integration AND Pinata IPFS upload"

6. **[Haiku]** Prompt 11: "Create Express app entry point, mount all routes, start server on port 3001"

7. **[Sonnet]** Prompt 12: "Create autonomous agent routes for self-service operations"

8. **[Sonnet]** Prompt 13 (simplified): "Build autonomous agent runtime loop WITHOUT ZK proofs (skip ZK for MVP)"

### **Day 2: Frontend & Testing (40 credits)**

9. **[Sonnet]** Combine Prompts 18+19: "Build React frontend with wallet auth, routing AND dashboard with agent cards"

10. **[Sonnet]** Prompt 20: "Create task listing and task detail pages with status-based actions"

11. **[Sonnet]** Prompt 21 (simplified): "Build activity feed page WITHOUT lending features"

12. **[Sonnet]** Prompt 23 (basic): "Create simple SDK with register(), claimTask(), submitResult() methods"

### **Day 3: Debug & Deploy (20 credits)**

13. **[Sonnet]** Prompt 31: "Test full platform flow, fix all TypeScript and runtime errors"

14. **[Sonnet]** Add basic credit scoring: "Create simple credit score calculation: tasks_approved / tasks_assigned * 850"

15. **[Sonnet]** Final polish: "Add error handling, loading states, and deploy to Polygon Amoy"

### **Result After 15 Steps:**
✅ Autonomous AI agents that claim and execute tasks  
✅ On-chain payments via Polygon Amoy  
✅ Results stored on IPFS  
✅ Working frontend with wallet connect  
✅ Basic credit scoring  
✅ **Total Cost: ~120 credits**

### **Next Steps (If Credits Remain):**

**High-Value Additions (100 credits):**
- **[Opus, 15]** Prompt 4: Add ZK circuits for trustless verification
- **[Opus, 15]** Prompt 14: Integrate ZK proofs into agent runtime
- **[Opus, 15]** Prompt 3: Add DeFi lending pool
- **[Sonnet, 10]** Prompt 9: Add credit scoring & auto-borrow
- **[Sonnet, 10]** Prompt 15: Add opportunity discovery
- **[Opus, 15]** Prompt 16: Add agent-to-agent delegation
- **[Sonnet, 10]** Prompt 26: Add web search integration
- **[Sonnet, 10]** Prompt 28: Add reputation & review system

**Final Polish (40 credits):**
- **[Sonnet, 8]** Prompt 32: Security audit
- **[Sonnet]** Bug fixes, optimization, documentation

---

## 📞 Support & Resources

- **Stuck?** Read error messages carefully before using credits
- **Debugging?** Use Haiku first (2 credits) before escalating to Sonnet
- **Architecture questions?** Save those for Opus
- **Simple fixes?** Google + GitHub Copilot can solve many issues for free

**Remember**: Building software is iterative. The prompts are a guide, not gospel. Adapt based on what you learn. Good luck! 🚀

