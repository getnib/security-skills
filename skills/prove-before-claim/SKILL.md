---
name: prove-before-claim
description: Before reporting any bug or security finding, write and run a test against the real code that fails because of the bug.
---
# Prove before you claim

A finding counts only when a test you ran demonstrates the bad state on the real code.

1. Write a reproducible test against the real repository at a named commit (no mocked targets, no stubbed security checks, no re-implemented logic).
2. Run the test and capture the exact command and full output.
3. Run a control case with honest input to verify normal behavior passes; a test that fails on honest input proves nothing.
4. Verify the test drives a real reachable entry point rather than feeding impossible internal arguments to a private helper.
5. Never write "likely", "could", or "appears vulnerable" without an executed reproduction.
