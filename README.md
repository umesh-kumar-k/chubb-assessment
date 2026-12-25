# Insurance Settlement Workflow

# Insurance Settlement Breakdown

# Existing System/Component Analysis

## 1. Policy System (Policy Engine)

### Type 

    - COBOL on Mainframe
    - DB: Not confirmed 
        - DB2/IMS/VSam inferred from common mainframe systems implementation

### Reference

    - https://sapiens.com/resources/blog/insurance-policy-administration-guide/

### Existing

    - Policy Data stored on Mainframe
    - Nigtly Batch ETL Jobs to send policy details to Claims Core DB

### Proposed

    - Retain Existing mechanism
    - Add Change Data Capture mechanism & publish an event to MQ when a policy has changed 
    - A new service in Claims Core will read from the MQ & add entry to Redis in-memory key/value store
    - The Redis store will be cleared after nightly ETL job is run
    
    - Reasoning:
        - Same Day Settlement will be rejected for policies which have the policy id in the Redis store

