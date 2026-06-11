# Product Requirements Document (PRD)

# ApexLedger

## Overview

ApexLedger is a modern digital banking platform designed to simulate core banking operations used by financial institutions. The platform provides secure customer onboarding, account management, fund transfers, transaction ledgering, audit logging, and automated batch processing.

The objective is to demonstrate enterprise-grade backend development using ASP.NET Core, Entity Framework Core, SQL Server, Clean Architecture, and REST APIs.

---

# Problem Statement

Traditional portfolio projects focus on simple CRUD operations and fail to demonstrate real-world banking concepts such as transaction integrity, auditability, ledger accounting, and batch processing.

ApexLedger addresses this by implementing a simplified core banking system that models how financial institutions manage accounts, transfers, and financial records.

---

# Goals

## Primary Goals

* Build a production-style banking platform
* Demonstrate Clean Architecture principles
* Implement secure authentication and authorization
* Support account management and fund transfers
* Maintain an immutable transaction ledger
* Provide audit logging for all critical actions

## Secondary Goals

* Demonstrate batch processing capabilities
* Showcase CI/CD and deployment workflows
* Provide API documentation using Swagger
* Implement automated testing

---

# User Roles

## Customer

Capabilities:

* Register account
* Login
* View profile
* View bank accounts
* View transaction history
* Transfer funds
* Manage beneficiaries

## Banker

Capabilities:

* Create customer accounts
* Approve account requests
* View customer information
* Review transaction activity
* Investigate transfer issues

## Administrator

Capabilities:

* Manage users
* Manage roles and permissions
* View audit logs
* View system reports
* Monitor batch jobs

---

# Functional Requirements

## Module 1: Authentication & Authorization

### Features

* User registration
* Secure login
* JWT authentication
* Refresh token support
* Password hashing
* Role-based access control

### Acceptance Criteria

* Users can authenticate successfully
* Unauthorized access is blocked
* Access permissions are enforced by role

---

## Module 2: Customer Management

### Features

* Create customer profile
* Update customer profile
* View customer details
* Customer status management

### Acceptance Criteria

* Customer records are stored securely
* Changes are tracked through audit logs

---

## Module 3: Account Management

### Features

* Open account
* Close account
* View balance
* View account details

### Supported Account Types

* Savings Account
* Current Account

### Acceptance Criteria

* Each account receives a unique account number
* Account status is maintained correctly

---

## Module 4: Fund Transfer Engine

### Features

* Transfer between accounts
* Balance validation
* Transfer history
* Transfer status tracking

### Business Rules

* Insufficient balance prevents transfer
* Self-transfer is not allowed
* All transfers must be transactional

### Acceptance Criteria

* Transfers complete atomically
* Failed transactions are rolled back
* Transaction history is retained

---

## Module 5: Double Entry Ledger

### Features

* Debit entries
* Credit entries
* Ledger reconciliation

### Business Rules

Every financial transaction must generate:

* One debit entry
* One credit entry

### Acceptance Criteria

* Ledger remains balanced
* All account balances can be derived from ledger entries

---

## Module 6: Beneficiary Management

### Features

* Add beneficiary
* Remove beneficiary
* View beneficiary list

### Acceptance Criteria

* Customers can save frequent recipients
* Duplicate beneficiaries are prevented

---

## Module 7: Transaction History

### Features

* Account statement
* Transaction filtering
* Transaction search

### Acceptance Criteria

* Customers can retrieve transaction history
* Data is paginated and searchable

---

## Module 8: Audit Logging

### Features

* User activity logging
* Data change tracking
* Security event logging

### Audit Events

* Login
* Profile update
* Account creation
* Fund transfer
* Administrative actions

### Acceptance Criteria

* Every critical action is logged
* Audit records cannot be modified

---

## Module 9: Batch Processing

### Features

* Daily interest calculation
* Scheduled job execution
* Job monitoring

### Acceptance Criteria

* Jobs execute automatically
* Execution results are stored
* Failed jobs are logged

---

# Non-Functional Requirements

## Security

* JWT Authentication
* Password hashing
* Input validation
* SQL injection prevention
* Secure API endpoints

## Performance

* API response under 500ms for standard operations
* Database queries optimized with indexing

## Reliability

* Transaction rollback support
* Error handling middleware
* Structured logging

## Scalability

* Service-oriented architecture
* Separation of concerns
* Extensible module design

---

# Technical Architecture

## Backend

* ASP.NET Core 8
* C#
* Web API
* MVC

## Database

* Microsoft SQL Server
* Entity Framework Core

## Authentication

* JWT
* Refresh Tokens

## Documentation

* Swagger / OpenAPI

## Testing

* xUnit
* Integration Testing

## DevOps

* Docker
* GitHub Actions
* CI/CD Pipeline

---

# Database Entities

Users

Roles

Customers

Accounts

Transactions

LedgerEntries

Beneficiaries

AuditLogs

BatchJobs

InterestHistory

RefreshTokens

---

# Success Metrics

* Successful customer registration
* Successful account creation
* Successful fund transfer
* Zero ledger imbalance
* Complete audit trail coverage
* Automated batch job execution

---

# Future Enhancements

* Multi-currency accounts
* Fixed deposits
* Loan management
* Investment portfolio module
* SMS and email notifications
* Azure deployment
* Microservices architecture
* Event-driven processing
