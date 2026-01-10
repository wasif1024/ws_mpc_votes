# WebSocket MPC Voting System

A production-ready confidential voting system built on Solana using Arcium MPC (Multi-Party Computation). This system enables private, encrypted voting with verifiable results, demonstrating enterprise-grade privacy-preserving applications on the Solana blockchain through Arcium's confidential computing infrastructure.

![Encrypted Votes](assets/encryptedvotes.png)

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [System Components](#system-components)
- [Data Structures](#data-structures)
- [Event System](#event-system)
- [Workflow](#workflow)
- [Security Features](#security-features)
- [Technology Stack](#technology-stack)
- [Development and Testing](#development-and-testing)

## Overview

The WebSocket MPC Voting System provides a secure and privacy-preserving solution for conducting polls and elections on the Solana blockchain. By leveraging Arcium's decentralized MPC network, the system ensures that individual votes remain encrypted and private throughout the entire voting process, while still enabling verifiable and transparent final results.

### Key Features

- **End-to-End Encryption**: Votes are encrypted client-side using x25519 key exchange before submission
- **Confidential Computation**: Vote counting occurs off-chain in Arcium's secure MPC network
- **Verifiable Results**: Cryptographic proofs ensure result integrity without revealing individual votes
- **Multi-Poll Support**: Create and manage multiple concurrent polls with independent vote tallies
- **Event-Driven Architecture**: Real-time event emission for vote casting and result revelation
- **Production Ready**: Comprehensive test suite covering full voting workflow lifecycle

### Core Functionality

The system supports three primary operations:

- **Poll Creation**: Initialize new polls with encrypted vote tallies that remain private during the voting period
- **Vote Casting**: Enable users to cast encrypted votes (yes/no) that are tallied confidentially using multi-party computation
- **Result Revelation**: Allow authorized poll creators to reveal final results, showing which side won without exposing individual vote choices or exact vote counts

All vote counting operations are performed off-chain within Arcium's secure MPC network, ensuring complete vote privacy while maintaining cryptographic verifiability of results on-chain.

## Prerequisites

### Required Software

- **Rust**: Latest stable version (1.70+)
- **Solana CLI**: v1.18.0 or later
- **Anchor Framework**: v0.30.0 or later
- **Node.js**: v18.0 or later
- **Yarn** or **npm**: For dependency management
- **Docker**: Required for Arcium local development and must be running before executing Arcium commands

### Required Accounts and Configuration

- Solana keypair configured for development (default: `~/.config/solana/`)
- Arcium environment variables configured (see `@arcium-hq/client` documentation)
- Access to Arcium MPC network (localnet/devnet/mainnet)

### Installation

Install Solana CLI, Anchor Framework, and Node.js dependencies. Ensure Docker is installed and running as it is required for Arcium local development.

## Getting Started

### Important Setup Requirements

**Before running any commands, ensure you have completed the following setup steps in the project directory:**
1. Run `arcium build` to build the Arcium computation definitions
2. Run `arcium localnet` to start the Arcium local network
3. Make sure Docker is installed and running, as it is required for Arcium local development

### Quick Start

1. **Build the program**: Run `anchor build`

2. **Start local validator** (optional, if running tests locally): Run `solana-test-validator`

3. **Run tests**: Run `anchor test`

### Configuration

The test suite supports multiple environment configurations:

- **Localnet**: Uses `ARCIUM_CLUSTER_PUBKEY` from environment variables
- **Devnet/Testnet**: Configure `CLUSTER_OFFSET` constant in test file
- **Mainnet**: Configure production cluster offset and network settings

## Architecture

### Project Structure

This project follows a dual-codebase architecture similar to standard Solana Anchor projects:

- **`programs/`**: Contains the Solana program with on-chain instructions for poll management, voting, and result revelation
- **`encrypted-ixs/`**: Contains confidential computing instructions written in Arcis, Arcium's Rust-based framework for defining MPC operations

### Confidential Computing Model

The system operates on a hybrid computing model:

- **Plaintext Operations**: Standard Solana program instructions handle public data such as poll metadata, user accounts, and authorization checks
- **Confidential Operations**: Vote counting and aggregation occur off-chain within Arcium's MPC network, ensuring individual votes remain encrypted

Each confidential operation follows a three-step pattern:
1. **Initialization**: An on-chain instruction queues the computation with encrypted inputs
2. **MPC Execution**: The computation runs off-chain in Arcium's secure network
3. **Callback Processing**: An on-chain callback instruction receives and verifies the MPC result

## System Components

### Vote Statistics Initialization

The `init_vote_stats` component initializes encrypted vote counters for newly created polls. This operation sets up the confidential state that will track yes and no votes throughout the voting period, with both counters starting at zero in encrypted form.

### Vote Processing

The `vote` component processes individual encrypted votes and updates the encrypted vote tallies. Each vote is processed confidentially within the MPC network, incrementing the appropriate counter (yes or no) without revealing the voter's choice or the current vote totals.

### Result Revelation

The `reveal_result` component decrypts and reveals the final voting outcome. This operation can only be executed by the poll's authorized creator and provides a boolean result indicating which side received more votes, without exposing individual vote choices or exact vote counts.

## Data Structures

### Poll Account

Each poll is represented by a `PollAccount` structure that stores:

- **Poll Metadata**: Unique identifier, question text, and creator authority
- **Encrypted Vote State**: Two 32-byte ciphertexts representing encrypted yes and no vote counters
- **Cryptographic Nonce**: A nonce used for maintaining cryptographic integrity of the encrypted state
- **Account Metadata**: Standard Solana account information including bump seed

The encrypted vote state ensures that vote tallies remain confidential throughout the voting process, only being decrypted during the authorized result revelation phase.

## Event System

The program implements a comprehensive event-driven architecture for tracking voting activity:

### Event Types

- **`voteEvent`**: Emitted when votes are successfully cast
  - Contains: `pollId`, `timestamp`, and encrypted vote data
  - Used for: Audit trails, real-time monitoring, and off-chain analytics

- **`revealResultEvent`**: Emitted when poll results are revealed
  - Contains: `pollId`, `output` (boolean winner), and `timestamp`
  - Used for: Result verification and public outcome announcement

### Event Handling

The test suite includes an `awaitEvent` utility function that:
- Registers event listeners for specific event types
- Waits for event emission asynchronously
- Automatically cleans up listeners after event receipt
- Provides type-safe event handling with TypeScript generics

These events enable off-chain monitoring, auditing, and real-time dashboards while maintaining complete vote privacy throughout the voting process.

## Workflow

### Phase 1: Setup and Initialization

1. **Computation Definition Setup**: Initialize all required computation definitions
   - `init_vote_stats`: Initializes encrypted vote counters for new polls
   - `vote`: Processes individual encrypted votes and updates tallies
   - `reveal_result`: Decrypts and reveals final voting outcomes

2. **Key Exchange**: Establish cryptographic keys for vote encryption
   - Generate client-side x25519 keypair
   - Derive shared secret with Arcium MXE public key
   - Initialize Rescue cipher with shared secret

### Phase 2: Poll Creation

1. A poll creator initializes a new poll with:
   - Unique poll identifier (u32)
   - Question text (max 50 characters)
   - Cryptographic nonce for integrity
   - Computation offset for MPC execution

2. The system creates a poll account with:
   - Encrypted vote counters initialized to zero (as ciphertexts)
   - Poll metadata (ID, question, authority)
   - PDA bump seed for account derivation

3. The poll becomes active and ready to accept votes after computation finalization

### Phase 3: Voting Phase

1. **Vote Preparation**:
   - Client encrypts vote choice (yes/no) using Rescue cipher
   - Generates encryption nonce for this specific vote
   - Prepares ciphertext and public key for submission

2. **Vote Submission**:
   - Queue vote computation to Arcium MPC network
   - Submit encrypted vote along with poll ID and computation offset
   - Wait for computation finalization

3. **Vote Processing**:
   - MPC network processes vote confidentially
   - Encrypted vote tallies are updated without revealing individual votes
   - Vote event is emitted with timestamp for audit purposes

### Phase 4: Result Revelation

1. **Authorization Check**: Verify poll authority (only creator can reveal results)

2. **Result Decryption**:
   - Queue reveal computation to Arcium MPC network
   - MPC network decrypts final vote tallies
   - System determines winner (boolean: true for yes majority, false for no majority)

3. **Result Announcement**:
   - `revealResultEvent` is emitted with final outcome
   - Result can be verified on-chain through cryptographic proofs
   - Individual votes and exact counts remain private

## Security Features

### Privacy Guarantees

- **End-to-End Encryption**: Votes are encrypted client-side before submission using x25519 key exchange and Rescue cipher
- **On-Chain Ciphertext Storage**: Vote tallies are stored exclusively as ciphertexts on-chain, never as plaintext
- **No Intermediate Reveals**: Vote counts remain encrypted throughout the entire voting period
- **Individual Vote Privacy**: No voter can be linked to their vote choice, even after results are revealed

### Verifiability

- **Cryptographic Proofs**: All MPC computations produce zero-knowledge proofs that can be verified on-chain
- **Result Integrity**: Final results are cryptographically verifiable through Arcium's proof system
- **Audit Trails**: Vote events provide timestamped audit logs without compromising voter privacy
- **Transparent Process**: The computation logic is verifiable while maintaining vote secrecy

### Authorization

- **Poll Creation**: Only authorized poll creators can initialize new polls
- **Result Revelation**: Strict access control ensures only poll authorities can reveal results
- **Vote Casting**: Open to all authenticated users while maintaining vote privacy
- **Account Constraints**: On-chain validation ensures proper account relationships and ownership

### Confidential Computing

- **Decentralized MPC Network**: Vote counting operations execute off-chain in Arcium's secure, decentralized MPC network
- **Threshold Security**: The MPC network ensures no single party (or colluding minority) can decrypt votes independently
- **Cryptographic Integrity**: All operations maintain cryptographic guarantees for both integrity and privacy
- **Secure Computation**: Vote aggregation occurs in a trusted execution environment with verifiable computation proofs

### Defense in Depth

- **Multiple Encryption Layers**: Client-side encryption + MPC network protection
- **Nonce Management**: Cryptographic nonces prevent replay attacks and ensure uniqueness
- **Account Validation**: Multiple layers of account constraints and ownership checks
- **Event Verification**: Events provide additional audit capabilities while maintaining privacy

## Technology Stack

### Core Technologies

- **Anchor Framework v0.30+**: Solana program development framework providing type-safe account management and IDL generation
- **Arcium Anchor**: Production-ready integration layer for MPC operations on Solana, enabling seamless confidential computing
- **Arcium Client SDK**: TypeScript/JavaScript SDK for interacting with Arcium's MPC network and managing computation definitions
- **Arcis Framework**: Domain-specific language for defining confidential computing circuits in Rust

### Development Tools

- **TypeScript**: Strongly-typed client-side integration and comprehensive test utilities
- **Chai**: Assertion library for test validation
- **Solana Web3.js**: Low-level Solana blockchain interaction
- **x25519**: Elliptic curve cryptography for secure key exchange and vote encryption

### Cryptographic Primitives

- **Rescue Cipher**: Arcium's symmetric encryption scheme for encrypting vote data
- **x25519 Key Exchange**: Elliptic curve Diffie-Hellman for establishing shared secrets
- **BN (BigNumber)**: Big integer arithmetic for handling large numeric values and offsets

### Project Structure

The project follows a standard Anchor project structure with programs, tests, and encrypted instructions directories. Configuration files include Anchor.toml for Anchor settings and Arcium.toml for Arcium-specific configuration.

## Development and Testing

### Test Suite Overview

The project includes a comprehensive, production-grade test suite located in `tests/ws_mpc_votes.ts` that demonstrates the complete voting workflow lifecycle. The test suite covers:

#### Test Coverage

- **Computation Definition Initialization**: Tests for initializing all three computation definitions (`init_vote_stats`, `vote`, `reveal_result`)
- **Multi-Poll Management**: Creates and manages multiple concurrent polls (IDs: 420, 421, 422)
- **Full Voting Workflow**: Complete end-to-end testing from poll creation to result revelation
- **Encryption/Decryption**: Demonstrates client-side vote encryption using x25519 key exchange
- **Event Handling**: Tests asynchronous event emission and handling for both vote and reveal events
- **Computation Finalization**: Verifies proper handling of Arcium MPC computation lifecycle

#### Key Test Features

**Configuration Management**
- Configurable cluster offset for localnet/devnet/testnet environments
- Environment-aware account address derivation
- Retry logic with exponential backoff for MXE public key fetching (20 attempts, 500ms delay)

**Encryption Workflow**
The test suite demonstrates client-side vote encryption using x25519 key exchange and Rescue cipher for secure vote transmission.

**Complete Workflow Test**
The `Vote Test` demonstrates:
1. **Setup Phase**: Initialize all computation definitions required for voting
2. **Poll Creation Phase**: Create multiple polls with encrypted initial states
3. **Vote Casting Phase**: Cast encrypted votes for each poll and await confirmation
4. **Result Revelation Phase**: Reveal results and verify correctness against expected outcomes

**Helper Functions**
- `initVoteStatsCompDef()`: Initializes vote statistics computation definition
- `initVoteCompDef()`: Initializes vote processing computation definition
- `initRevealResultCompDef()`: Initializes result revelation computation definition
- `getMXEPublicKeyWithRetry()`: Robust MXE public key fetching with retry logic
- `getClusterAccount()`: Environment-aware cluster account resolution

### Running Tests

Run all tests using `anchor test`. For verbose output, use `anchor test --skip-local-validator`. To run a specific test suite, use `anchor test -- --grep "Vote Test"`.

### Test Utilities

The test suite includes several utility functions for common operations:

- **Account Derivation**: Helper functions for deriving Arcium-specific accounts (MXE, mempool, executing pool, computation accounts)
- **Event Handling**: Type-safe event listener utilities with automatic cleanup
- **Transaction Building**: Partial account specification for complex Arcium computations using `.accountsPartial()`
- **Key Management**: Secure keypair reading from configuration files

### Integration Patterns

The test suite demonstrates best practices for:

- **Account Specification Methods**: Proper use of `.accounts()`, `.accountsPartial()`, and `.accountsStrict()`
- **Computation Lifecycle**: Proper handling of queue → finalize → callback workflow
- **Error Handling**: Retry logic and graceful error recovery
- **Type Safety**: Full TypeScript type inference for Anchor-generated types

#### Account Specification Methods

Anchor provides three methods for specifying accounts when building transactions:

**`.accounts({ ... })`** - Standard account specification: Provides all required accounts explicitly. Used for standard Solana program instructions where all accounts can be derived, such as initializing computation definitions where all account addresses can be calculated.

**`.accountsPartial({ ... })`** - Partial account specification: Provides only accounts that cannot be automatically derived. Anchor automatically derives remaining accounts from the IDL. Essential for Arcium computations where some accounts (like PDAs) need client-side derivation, such as queueing computations with dynamically generated computation offsets.

**`.accountsStrict({ ... })`** - Strict account specification: Requires all accounts to be provided explicitly with no automatic derivation. Validates that provided accounts match exactly what's expected. Useful for ensuring account relationships and preventing derivation errors. More verbose but provides maximum control and validation.

**When to Use Each Method:**
- Use `.accounts()` for standard instructions with fully derivable accounts
- Use `.accountsPartial()` for Arcium computations and complex PDAs that require client-side calculation
- Use `.accountsStrict()` when you need explicit validation of all account addresses

For detailed implementation examples and integration patterns, refer to the comprehensive test suite located in the `tests/` directory.

## Summary

The WebSocket MPC Voting System represents a production-ready implementation of confidential computing on Solana, demonstrating how privacy-preserving applications can be built using Arcium's MPC network. The system provides:

- **Complete Privacy**: End-to-end encryption with votes remaining confidential throughout the process
- **Full Verifiability**: Cryptographic proofs ensure result integrity without revealing individual votes
- **Enterprise Readiness**: Comprehensive test suite, error handling, and production-grade architecture
- **Developer Experience**: Type-safe APIs, clear documentation, and well-structured codebase

This implementation serves as both a practical voting system and a reference implementation for building other confidential computing applications on Solana using Arcium's infrastructure.

## Additional Resources

- [Arcium Documentation](https://docs.arcium.com)
- [Anchor Framework Documentation](https://www.anchor-lang.com)
- [Solana Program Library](https://spl.solana.com)
- [Arcium Client SDK](https://github.com/arcium-hq/arcium-client)
