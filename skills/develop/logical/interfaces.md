# Interfaces that are not HTTP

Read only the rows for what this task delivers. Answers come from the spec (`API surface`, `Value sourcing`), then from how the project already does it. These are points to get right, not a questionnaire: ask only when an answer changes the requested behavior and neither has it, as a spec gap (`flow/build.md` Step 2), and go on with the ready work. Never add a queue, scheduler, database, HTTP host or monitoring product to satisfy a row.

| Interface | Get right | Useful proof |
|---|---|---|
| **Worker, scheduled job** | Trigger, and the timezone of the schedule · overlapping runs, also with several instances · a missed run · stop signal: finish or abandon the current item cleanly · what is retried, how often · one bad item must not lose the rest · where a restart resumes · how someone sees that it failed | Run one controlled iteration. Run it again. Interrupt it, then restart |
| **Message consumer** | The contract and its version · validate before acting · which field identifies a message · acknowledge only after the effect is safely stored · retry limit, then the existing dead letter or failure path · order, if it matters | Deliver one message twice, one invalid message, one whose processing fails |
| **Message producer** | Who owns the schema · the event and the stored change must not disagree: use the project's pattern (outbox, same transaction), none and it matters → a gap | The event is published once per change, and not when the change fails |
| **Import** | Format, encoding, header and size limits · which rows are rejected and how that is reported · all or nothing, or partial · running the same file again · interruption halfway | A temporary file with good, invalid and duplicate rows, then the same file again |
| **Command line tool** | Arguments and their validation · output on stdout, errors on stderr · exit code for success, failure and partial success · confirmation before a destructive action · safe to run again | Valid, invalid and missing arguments, checking exit codes |
| **Report, export** | Who may see which rows, tenant filter applied in the query itself · filters · the timezone behind "today" and date ranges · format, encoding, number and date notation · spreadsheet formula injection when cells hold user input · empty result · large result: stream or page through it, don't load it all | Compare with known data: normal, empty, and a caller who may see only part |
| **Audit trail** | Actor (also for a job), action, resource, time, outcome, the business context required · failed and denied attempts, if required · commits together with the change, or its loss is noticed · no secrets, tokens or full sensitive records | Do the action, one denied attempt too, and read back the entries and what they leave out |

- A run that touches a shared queue, a real schedule or a live store follows *Live effects* in `SKILL.md`; one that writes to a database follows `logical-guide.md` Phase 2.
- An interface run only against a substitute stays "checked against a substitute" in the evidence note.
