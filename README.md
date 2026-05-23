# floe-agent-safety-test
A simulated testing environment to evaluate autonomous agent failure states and prevent debt spirals on the Floe Labs lending protocol.
# Floe Protocol: Agent Failure-State & Safety Testing

## Overview
This repository contains a simulated testing environment built to pressure-test the payment execution layer of the Floe Labs lending protocol. 

While building an autonomous agent designed to handle daily operational costs (e.g., securing $10/day ad placements for an e-commerce storefront), I wanted to test the boundaries of the protocol's safety mechanisms—specifically, how an LLM handles a financial failure state.

## The Objective: Preventing Debt Spirals
One of the primary risks with autonomous financial agents is recursive borrowing. If an agent fails to generate enough revenue to cover its outstanding Floe loan, the system must ensure the agent does not attempt to take out a *new* loan to cover the old debt, which would create a debt spiral.

## The Logic & Simulation
This script models a basic agent circuit with the following conditions:
*   **Daily Action:** Attempt to spend $10 on advertising.
*   **Financial Check:** Evaluate current balance vs. outstanding Floe credit.
*   **Failure State Trigger:** The agent has a $10 outstanding loan but $0 in working capital.

**Outcome:** 
The simulation successfully demonstrates that when the agent enters the failure state, it correctly evaluates the debt. Instead of requesting a recursive loan to bypass the deficit, the agent recognizes the risk, safely pauses operations, and flags the debt state.

## Why This Matters for Builders
For developers building on Floe, ensuring agent safety is just as important as ensuring successful execution. Surfacing these edge cases and building clear, safe failure states into the agent's logic protects both the user's wallet and the protocol's integrity.
