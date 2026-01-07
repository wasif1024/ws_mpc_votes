# WebSocket MPC Voting System

A confidential voting system built on Solana using Arcium MPC (Multi-Party Computation) that enables private, encrypted voting with verifiable results. This project demonstrates how to build privacy-preserving applications on Solana using Arcium's confidential computing infrastructure.

![Encrypted Votes](assets/encryptedvotes.png)

## Overview

This voting system provides a secure and privacy-preserving solution for conducting polls and elections on the Solana blockchain. By leveraging Arcium's MPC network, the system ensures that individual votes remain encrypted and private throughout the voting process, while still enabling verifiable and transparent results.

### Core Functionality

The system supports three primary operations:

- **Poll Creation**: Initialize new polls with encrypted vote tallies that remain private during the voting period
- **Vote Casting**: Enable users to cast encrypted votes (yes/no) that are tallied confidentially using multi-party computation
- **Result Revelation**: Allow authorized poll creators to reveal final results, showing which side won without exposing individual vote choices

All vote counting operations are performed off-chain within Arcium's secure MPC network, ensuring complete vote privacy while maintaining cryptographic verifiability of results on-chain.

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

The program emits events to track voting activity:

- **Vote Events**: Emitted when votes are successfully cast, including timestamps for audit purposes
- **Result Revelation Events**: Emitted when poll results are revealed, containing the final outcome

These events enable off-chain monitoring and auditing of voting activity while maintaining vote privacy.

## Workflow

### Poll Creation Phase

1. A poll creator initializes a new poll with a question and unique identifier
2. The system creates a poll account with encrypted vote counters initialized to zero
3. The poll becomes active and ready to accept votes

### Voting Phase

1. Users cast encrypted votes by submitting encrypted boolean values (yes/no)
2. Each vote is processed confidentially in the Arcium MPC network
3. The encrypted vote tallies are updated without revealing individual votes or current totals
4. Vote events are emitted for each successful vote cast

### Result Revelation Phase

1. The poll authority (creator) initiates result revelation
2. The MPC network decrypts the final vote tallies
3. The system determines which side received more votes
4. A result event is emitted with the final outcome

## Security Features

### Privacy Guarantees

- Individual votes remain encrypted throughout the voting process
- Vote tallies are stored as ciphertexts on-chain
- No intermediate vote counts are revealed during voting

### Verifiability

- All MPC computations produce cryptographic proofs
- Results are verifiable on-chain through Arcium's proof system
- Vote events provide audit trails without compromising privacy

### Authorization

- Only poll creators can initialize polls
- Only poll authorities can reveal results
- Vote casting is open to all users with proper authentication

### Confidential Computing

- Vote counting operations execute off-chain in Arcium's secure MPC network
- The MPC network ensures no single party can decrypt votes independently
- Cryptographic guarantees maintain integrity and privacy

## Technology Stack

This project leverages the following technologies:

- **Anchor Framework**: Solana program development and account management
- **Arcium Anchor**: Integration layer for MPC operations on Solana
- **Arcis Framework**: Domain-specific language for defining confidential computing circuits
- **TypeScript**: Client-side integration and testing utilities

## Development and Testing

The project includes comprehensive test suites demonstrating integration with the voting system. Test files provide examples of poll creation, vote casting, and result revelation workflows.

For detailed implementation examples and integration patterns, refer to the test suite located in the `tests/` directory.
