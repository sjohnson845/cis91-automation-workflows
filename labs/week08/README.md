
# Week 08 – E-commerce Order Fulfillment

## Workflows

### 1. Order Fulfillment Coordinator
[Open Workflow](https://n8n-cis091.codislabs.club/workflow/w35yBnPBFqmVn6Py)

Processes incoming orders, validates order data, calculates totals,
generates packing slips, and notifies the warehouse.

### 2. Order Error Monitor
[Open Workflow](https://n8n-cis091.codislabs.club/workflow/unrO8C0UT0N3m8Cz)

Captures workflow failures, formats error information, and logs
errors in the n8n Data Table.

## Testing

- Successful order processing.
- Validation failures (missing customer information and invalid items).
- Warehouse notification failure.
- Error Monitor successfully captured and logged a workflow failure.

## Files

- Order-Fulfillment-Coordinator.json
- Order-Error-Monitor.json
