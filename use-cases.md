# Use Cases: Shipment Exception Investigation Platform

## UC-01: Detect Potential Shipment Delay

The system analyzes shipment milestones and estimated arrival times to identify shipments that may miss their expected delivery commitments.

## UC-02: Detect Missed Milestones

The system identifies shipments for which expected operational milestones have not occurred within the defined timeframe.

## UC-03: Detect Stalled Shipments

The system identifies shipments with tracking inactivity beyond configurable thresholds and evaluates whether the inactivity represents a potential exception.

## UC-04: Classify Shipment Exceptions

The system classifies detected exceptions into predefined categories such as:

- ETA deviation
- Missed milestone
- Tracking inactivity

## UC-05: Prioritize Exceptions

The system assigns an investigation priority based on factors such as:

- Delivery commitment
- Estimated delay
- Shipment priority
- Exception severity

## UC-06: Investigate Shipment Exception

The system analyzes available shipment events, milestone history and contextual data to identify potential explanations for the exception.

## UC-07: Generate Investigation Summary

The system generates a structured summary containing:

- Shipment details
- Exception type
- Detection reason
- Supporting evidence
- Potential root cause
- Confidence or uncertainty
- Recommended next step

## UC-08: Recommend Next Action

The system suggests potential follow-up actions based on the identified exception and investigation findings.

## UC-09: Human Review

The user reviews the exception analysis, supporting evidence and recommended actions.

## UC-10: Track Exception Resolution

The system records the exception investigation, reviewer feedback, actions taken and eventual outcome where available.
