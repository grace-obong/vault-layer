# VaultLayer Protocol - README

## Overview

VaultLayer is a protocol built on the Stacks blockchain, enabling Bitcoin holders to unlock the dormant value of their Bitcoin (BTC) assets by leveraging them as collateral to borrow synthetic stablecoins. This allows users to maintain full exposure to Bitcoin’s potential appreciation while accessing instant liquidity. The protocol operates with over-collateralized vaults, automated risk controls, and settlement mechanisms tied to Bitcoin's base layer, ensuring security and finality.

## Features

* **Collateralized Loans**: Borrow synthetic stablecoins against BTC and STX without giving up ownership.
* **Over-Collateralization**: Ensures that loans are always backed by more collateral than they are worth to reduce risk.
* **Real-Time Risk Management**: Automated checks and liquidation protocols based on collateral ratios.
* **BTC Settlement**: The protocol leverages Stacks for finality and settlement, utilizing Bitcoin’s security model.
* **Instant Liquidity**: Access to funds without needing to sell assets or wait for approval.

## System Overview

VaultLayer allows users to deposit BTC or STX into a vault, from which they can mint loans in the form of synthetic stablecoins. The loans are secured by over-collateralization, ensuring a buffer between the collateral's value and the loan's value. Users can repay loans with interest over time, and positions are automatically liquidated if the collateral ratio drops below a defined threshold.

Key components of the system:

1. **Platform Configuration**: Set initial parameters like collateral ratios and liquidation thresholds.
2. **Vaults & Loans**: Users can deposit assets into a vault, borrow against their holdings, and track loan performance.
3. **Price Oracles**: Real-time asset pricing (BTC and STX) feeds into the protocol to calculate collateral ratios.
4. **Risk Controls**: The protocol automatically checks whether collateral is sufficient to cover the loan value, triggering liquidation if needed.
5. **Fees and Metrics**: A fee structure is implemented for transactions, and protocol performance metrics are tracked for transparency.

## Contract Architecture

The VaultLayer protocol is structured around several key components:

### Constants & Error Codes

* **Contract Owner**: The contract owner is defined as the transaction sender for all administrative actions.
* **Valid Assets**: BTC and STX are supported as collateral assets.
* **Error Codes**: A set of error constants ensures consistency in the feedback provided to users.

### State Variables

* **Platform Configuration**: Tracks platform initialization, minimum collateral ratios, liquidation thresholds, and fee rates.
* **Protocol Metrics**: Maintains counters for the total BTC locked in vaults and the total loans issued by the platform.

### Data Maps

* **Loan Registry**: Stores detailed information about loans, including borrower information, collateral amounts, and loan statuses.
* **User Loan Index**: Tracks loans for each user, enabling efficient querying of active loans.
* **Price Oracle**: A mapping of assets (BTC and STX) to their respective prices.

### Core Protocol Operations

* **Loan Request**: Users can request loans by providing collateral. The loan amount is determined by the collateral-to-loan ratio and the prevailing BTC price.
* **Repayment**: Users can repay their loans along with interest, updating the loan’s status to "repaid" and releasing collateral back to the user.
* **Liquidation**: The protocol automatically checks the collateralization ratio and liquidates the loan if it falls below the liquidation threshold.

## Contract Functions

### Read-Only Functions

* **get-loan-details**: Retrieve detailed information about a specific loan by its ID.
* **get-user-loans**: Fetch the list of active loans for a given user.
* **get-platform-stats**: Fetch protocol-level statistics like the total BTC locked and loans issued.
* **get-valid-assets**: Retrieve the list of supported assets (BTC, STX).

### Administrative Functions

* **initialize-platform**: Initialize the protocol platform by the contract owner.
* **update-collateral-ratio**: Update the minimum collateral ratio required for loan requests.
* **update-liquidation-threshold**: Modify the liquidation threshold, the point at which under-collateralized loans are liquidated.
* **update-price-feed**: Update the price feed for collateral assets like BTC and STX.

### Core Operations

* **deposit-collateral**: Deposit BTC or STX into the platform to begin using the protocol.
* **request-loan**: Request a loan by depositing collateral. A loan ID is issued if the collateral meets the required ratio.
* **repay-loan**: Repay an existing loan, including the principal and interest, and return the collateral.

## Data Flow

1. **User Deposits Collateral**:

   * Users deposit BTC or STX into the vault.
   * The deposited amount is tracked and contributes to the total BTC locked in the system.

2. **Loan Request**:

   * A user requests a loan by providing collateral (BTC or STX).
   * The protocol checks if the collateral is sufficient based on the current BTC price and the minimum collateral ratio.
   * If the collateral is sufficient, the loan is issued, and a loan ID is created.
   * The loan details (borrower, collateral, loan amount, etc.) are stored in the loan registry.

3. **Loan Repayment**:

   * Users can repay the loan at any time.
   * Repayment includes the loan amount and interest accrued.
   * The loan is marked as “repaid,” and the collateral is released back to the user.

4. **Liquidation**:

   * The protocol monitors the collateral ratio.
   * If the collateral-to-loan ratio falls below the liquidation threshold, the loan is liquidated.
   * Liquidation results in the borrower’s collateral being forfeited to cover the loan amount.

## Risk & Security

* **Over-Collateralization**: VaultLayer ensures all loans are over-collateralized to minimize the risk of defaults.
* **Liquidation Mechanism**: Automated liquidation ensures that the platform’s solvency is maintained, even in volatile market conditions.
* **Price Oracles**: Reliable and accurate price feeds are crucial for determining loan-to-collateral ratios. VaultLayer uses an integrated price oracle to pull real-time prices.
