# How would you turn these into routines?

- **Deploy verifier**
  Your CD pipeline can POST after every deploy. How does a routine decide if the deploy is healthy? What signals does it check? Where does it post the go/no-go — and does it ever roll back on its own?

- **On-call investigator**
  Your alerting can POST the payload to a routine. How does it triage before a human opens their laptop? What does it hand the on-call engineer? Where's the line between "investigate" and "act?"

- **Backlog triager**
  How can a routine comb your backlog? Do you let it triage on its own? How do you build confidence that a bug is worth addressing?
