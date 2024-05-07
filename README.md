# secure-agent-hub

A modular infrastructure built for secure agent deployment, privileged access control, and comprehensive operational testing.

This repository contains a modular Go application designed to serve as a central hub for managing, securing, and operationalizing privileged agents. It focuses on secure interaction, configuration handling, system telemetry, and rigorous operational testing to ensure deployment integrity and policy enforcement.

## 🚀 Features

- **Secure Agent Deployment:** Provides the infrastructure necessary for securely deploying and managing sophisticated agents.
- **Privileged Access Control:** Implements mechanisms for robust access control and operational separation for various components.
- **Modular Design:** The system is built with modular Go packages, allowing components (such as data persistence, API handlers, core supervision, and external integration logic) to be managed independently.
- **Comprehensive Operational Testing:** Includes extensive unit and integration testing (Go tests) designed to validate functionality, adherence to internal standards, and robust fault tolerance.
- **Agent System Simulation:** Includes components for simulating external services and interacting with underlying system calls (e.g., Linux/TPM).
- **API and Service Integration:** Provides endpoints and handlers for various communication flows, including GitHub and specialized tool integration.

## ⚙️ Architecture Overview

The Secure Agent Hub operates on a decoupled architecture, utilizing clear interfaces for agent management, data storage, and external provider integrations.

**Core Components Include:**
*   **Core Engine:** Manages agent orchestration (`supervisor`, `actor`), security configurations (`conditions`, `baseline`), and communication protocols.
*   **Data Layer:** Persistence options are available, currently utilizing SQLite for operational data storage (`db/sqlite_store`).
*   **API Layer:** Interfaces for handling external communication, including REST services (`rest.go`) and specialized providers (`github_provider`, `claudetool`).
*   **Agent Specific Logic:** Specialized services for agent deployment and interaction via modules like `ssh_tpm_agent`.
*   **Utilities:** Helper modules for configuration streaming, style handling, and file reading.

## 🛠️ Getting Started

This project is written in Go and uses Terraform definitions for infrastructure provisioning.

### Prerequisites

- Go (version 1.18 or later)
- Terraform (optional, if infrastructure defined in root context)

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/jbergen182/secure-agent-hub.git
cd secure-agent-hub
```

2. **Set up Dependencies:**
Install necessary Go modules.
```bash
go mod init secure-agent-hub
go mod tidy
```

3. **Run Tests:**
Execute the comprehensive test suite to ensure all operational logic is functional and secure.
```bash
go test ./...
```

## 📚 Further Documentation

For detailed implementation methods, schema definitions, and advanced usage examples, please consult the source code within the repository and review the internal testing suite.