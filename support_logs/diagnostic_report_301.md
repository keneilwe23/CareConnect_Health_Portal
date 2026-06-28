# Diagnostic Report 301 - Scheduler Delay Issue

## Error Summary
The appointment scheduler in the CareConnect Health Portal is experiencing delayed processing of appointment confirmations. Users report significant lag between booking submission and email confirmation delivery.

## Affected Components
- SchedulerService.js
- Email notification service
- Appointment queue processor

## Observed Symptoms
- Delayed confirmation emails (5–15 minutes delay)
- Intermittent scheduler response lag
- Increased queue processing time during peak hours

## Suspected Cause
The issue appears to be caused by incorrect asynchronous handling in SchedulerService.js, where email dispatch is not properly awaited, causing backlog in the event queue.

## Initial Conclusion
Inefficient async flow and unoptimized queue handling are likely responsible for the delays.