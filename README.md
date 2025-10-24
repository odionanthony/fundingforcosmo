## CosmoFund Decentralized Crowdfunding Smart Contract

## Summary
This CosmoFund smart contract and documentation.  
CosmoFund is a decentralized crowdfunding platform for space exploration projects.  
It enables users to propose projects, contribute funds, vote on proposals, and manage project outcomes through smart contracts on the Stacks blockchain.

## Key Features
- Decentralized crowdfunding for space exploration projects
- Voting mechanism for project selection and fund allocation
- Transparent fund management using Clarity smart contracts
- Project proposal submission and review process
- Reward system for contributors based on project success
- Project cancellation by creators (if no contributions have been made)
- Dynamic deadline extensions based on project progress

## Smart Contract Overview
Main functions implemented:
- `submit-project`: Submit a new space exploration project proposal  
- `contribute`: Contribute STX to a specific project  
- `vote`: Vote on project proposals  
- `withdraw-funds`: Allow creators to withdraw funds once the goal is met  
- `refund`: Let contributors reclaim funds if the project fails  
- `cancel-project`: Cancel projects with no contributions  
- `extend-deadline`: Extend deadlines under specific conditions  

## Dynamic Deadline Extensions
Projects can be extended if:
- At least 75% of the funding goal is reached  
- The request is made before the current deadline  
- The extension is no longer than 30 days  
- The project has not been extended more than three times  

## Getting Started
### Prerequisites
- Clarinet (Clarity runtime and CLI)
- Node.js v14 or later
- Stacks Wallet for blockchain interaction

### Installation
```bash
git clone https://github.com/yourusername/cosmofund.git
cd cosmofund
npm install
clarinet deploy
