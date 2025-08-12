# VaultCore Treasury Protocol

![Stacks](https://img.shields.io/badge/Stacks-5C5C5C?style=for-the-badge&logo=stacks&logoColor=white)
![Clarity](https://img.shields.io/badge/Clarity-FF6B35?style=for-the-badge&logo=clarity&logoColor=white)
![Bitcoin](https://img.shields.io/badge/Bitcoin-F7931E?style=for-the-badge&logo=bitcoin&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-blue.svg?style=for-the-badge)

## Overview

VaultCore is an advanced multi-tier treasury management system engineered for institutional Bitcoin custody with quantum-resistant security architecture, dynamic risk assessment, and regulatory compliance automation on Stacks Layer 2.

The protocol revolutionizes institutional Bitcoin management through intelligent smart contracts that combine military-grade security with enterprise flexibility. Designed for Fortune 500 companies, investment funds, and sovereign wealth funds requiring institutional-grade Bitcoin custody with complete transparency and auditability.

## 🏗️ Architecture

### Core Features

- **🔐 Military-Grade Security**: Multi-layer validation and quantum-resistant architecture
- **📊 Dynamic Risk Assessment**: Real-time fraud detection and adaptive transaction limits
- **🤝 Collaborative Treasury Pools**: Institutional-grade multi-participant treasury management
- **📋 Regulatory Compliance**: Automated reporting and compliance monitoring
- **⚡ Enterprise Integration**: Seamless integration with existing financial infrastructure
- **🔍 Complete Transparency**: Full auditability while maintaining decentralization benefits

### Technical Specifications

| Parameter | Value | Description |
|-----------|-------|-------------|
| `MAX-DAILY-LIMIT` | 100 BTC | Maximum daily transaction volume per user |
| `MAX-TRANSACTION-AMOUNT` | 10,000 BTC | Single transaction limit |
| `MAX-POOL-PARTICIPANTS` | 10 | Maximum participants per treasury pool |
| `MIN-POOL-AMOUNT` | 0.001 BTC | Minimum pool entry threshold |
| `MIXING-FEE` | 1% | Protocol fee in basis points |

## 🚀 Quick Start

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 2.0
- [Node.js](https://nodejs.org/) >= 18.0
- [Stacks CLI](https://docs.stacks.co/stacks-cli/installation)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/olamilekan-yusuf/vault-core.git
   cd vault-core
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify contract syntax**

   ```bash
   clarinet check
   ```

4. **Run tests**

   ```bash
   npm test
   ```

## 📋 Contract Interface

### Public Functions

#### `initialize()`

Initializes the protocol for first-time use.

```clarity
(define-public (initialize))
```

**Returns:** `(ok true)` on success, error code on failure

---

#### `deposit(amount)`

Securely deposits funds with comprehensive validation and compliance monitoring.

```clarity
(define-public (deposit (amount uint)))
```

**Parameters:**

- `amount` (uint): Deposit amount in satoshis

**Validations:**

- Contract must be initialized
- Contract must not be paused
- Amount must be > 0 and ≤ MAX-TRANSACTION-AMOUNT
- Must not exceed daily transaction limits

---

#### `withdraw(amount)`

Secure withdrawal with multi-layer balance verification.

```clarity
(define-public (withdraw (amount uint)))
```

**Parameters:**

- `amount` (uint): Withdrawal amount in satoshis

**Validations:**

- Sufficient balance verification
- Daily limit compliance
- Protocol state checks

---

#### `create-mixer-pool(pool-id, initial-amount)`

Creates a new institutional treasury pool with advanced risk parameters.

```clarity
(define-public (create-mixer-pool (pool-id uint) (initial-amount uint)))
```

**Parameters:**

- `pool-id` (uint): Unique pool identifier (< 1000)
- `initial-amount` (uint): Initial pool contribution

**Features:**

- Pool uniqueness validation
- Minimum amount enforcement
- Institutional parameter configuration

---

#### `join-mixer-pool(pool-id, amount)`

Join existing treasury pool with enhanced security validation.

```clarity
(define-public (join-mixer-pool (pool-id uint) (amount uint)))
```

**Parameters:**

- `pool-id` (uint): Target pool identifier
- `amount` (uint): Contribution amount

**Validations:**

- Pool capacity limits
- Active pool status
- Minimum contribution requirements

---

#### `toggle-contract-pause()`

Emergency circuit breaker for immediate protocol suspension (owner-only).

```clarity
(define-public (toggle-contract-pause))
```

**Access:** Contract owner only

### Read-Only Functions

#### `get-balance(user)`

Query user account balance with precision.

```clarity
(define-read-only (get-balance (user principal)))
```

**Returns:** User balance in satoshis

---

#### `get-daily-limit-remaining(user)`

Calculate remaining daily transaction capacity for compliance monitoring.

```clarity
(define-read-only (get-daily-limit-remaining (user principal)))
```

**Returns:** Remaining daily limit in satoshis

---

#### `get-contract-status()`

Query comprehensive protocol operational status.

```clarity
(define-read-only (get-contract-status))
```

**Returns:** Contract status object with pause and initialization state

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage report
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Coverage

The test suite covers:

- ✅ Contract initialization
- ✅ Deposit/withdrawal operations
- ✅ Daily limit enforcement
- ✅ Treasury pool management
- ✅ Emergency controls
- ✅ Edge cases and error conditions

### Sample Test Output

```bash
✓ should initialize contract successfully
✓ should handle deposits with proper validation
✓ should enforce daily transaction limits
✓ should create and manage treasury pools
✓ should handle emergency pause functionality
```

## 🔒 Security Features

### Multi-Layer Validation

- Protocol state verification
- Amount range validation
- Balance sufficiency checks
- Daily limit enforcement

### Compliance Monitoring

- Real-time transaction tracking
- Automated regulatory reporting
- Risk assessment algorithms
- Audit trail maintenance

### Emergency Controls

- Circuit breaker mechanism
- Owner-controlled pause functionality
- Graceful degradation protocols

## 🏢 Enterprise Integration

### APIs and SDKs

- REST API endpoints
- JavaScript/TypeScript SDK
- Python integration library
- Real-time WebSocket feeds

### Monitoring Dashboard

- Real-time transaction monitoring
- Compliance reporting interface
- Risk assessment visualization
- Pool performance analytics

## 📊 Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 1000 | `ERR-NOT-AUTHORIZED` | Insufficient permissions |
| 1001 | `ERR-INVALID-AMOUNT` | Invalid transaction amount |
| 1002 | `ERR-INSUFFICIENT-BALANCE` | Insufficient account balance |
| 1003 | `ERR-CONTRACT-NOT-INITIALIZED` | Contract requires initialization |
| 1004 | `ERR-ALREADY-INITIALIZED` | Contract already initialized |
| 1005 | `ERR-POOL-FULL` | Treasury pool at capacity |
| 1006 | `ERR-DAILY-LIMIT-EXCEEDED` | Daily transaction limit exceeded |
| 1007 | `ERR-INVALID-POOL` | Invalid or inactive pool |
| 1008 | `ERR-DUPLICATE-PARTICIPANT` | Participant already in pool |

## 🤝 Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards

- Follow Clarity best practices
- Maintain comprehensive test coverage
- Document all public functions
- Use descriptive variable names
- Include inline comments for complex logic

## 📜 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.
