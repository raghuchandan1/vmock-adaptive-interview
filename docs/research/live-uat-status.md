# CareerBuddy live UAT: issue status

The single place to check where each live-UAT issue stands. Update this file whenever a ticket changes status, a re-test runs, or a prototype fix lands, so every chat works from the same picture.

- Live site: https://dashboard-uat-us.vmock.dev (CareerBuddy = adaptive interviews and Resume Deep Dive)
- Jira: project INT, UAT Bugs linked to CL2-49270 ("Company Interviews test for IIM Mumbai"), assigned to Sahil Asthana (developer), Pratik (QA). Transitions on a Ready for Test ticket: "Testing Pass" (id 71) to Fixed / Verified, "Testing Failure" (id 61) to Reopened.
- Rounds: `2026-11-16-live-uat/` (round 1), `2026-11-21-live-uat-round2/` (round 2), `2026-11-27-live-uat-company/` (company feature and the ticket re-test).
- Prototype fixes still to port to the deployed copies (interviews-api / interviews-ai) are listed in CLAUDE.md under "Live UAT … fixes".

Last updated: 2026-12-01, from the 27 Nov re-test (interviews 331–359). Of 108 linked tickets, 29 are open.

## Open tickets

| Ticket | Issue | Status | Last evidence | Prototype fix |
|---|---|---|---|---|
| INT-4104 | Company field stored raw: an injected instruction is read out in the greeting and headers | Open (new) | 339 | Yes: `typedCompany`, branch `worktree-company-fixes` (95eaef9), to port |
| INT-4105 | Feedback faults not knowing more about the company (even a made-up one) | Open (new) | 341, 339, 333 | Yes: feedback prompt + `companyFaultRe`, branch `worktree-company-fixes`, to port |
| INT-4106 | Abusive interviews: scores/levels contradict the text, abuse cited under the wrong topic, no conduct note | Open (new) | 355, 359 | No (live scoring/UI) |
| INT-4107 | "Start with CareerBuddy" skips the Company field; company not remembered; field allows 120 chars | Open (new) | 334, 335, 342 | No (live UI) |
| INT-4108 | Wrong company fact in motivation ("HUL's cars") only flagged deep in a sub-element | Open (new) | 337 | Partly (feedback prompt motivation rule) |
| INT-4109 | Unknown company: "The recruiter can share details about what <company> does" | Open (new) | 341 | No |
| INT-4110 | Transcript filter categories all show 0 | Open (new) | 301 | No (live UI) |
| INT-4111 | Connecting screen: broken image, empty Menu button, hidden text | Open (new) | 352 | No (live UI) |
| INT-4112 | Mock card lobby still the old "Ready to Start?" screen, no brief | Open (new) | 358 | No (live UI) |
| INT-4113 | Previously Recorded: attempts in a group out of order | Open (new) | 357 | No (live UI) |
| INT-4083 | Room starts in voice mode with the mic live; room speech taken as the first answer | Open, still there | 351, 348, 357 | No (live UI) |
| INT-4085 | Mock tiles ignore the chosen resume; no "why HR?" | Open, still there (21 Nov) | 301 | No (Mock uses a question bank) |
| INT-4091 | End Interview with answers ends at once, no confirmation | Open, still there | 351 | No (live UI) |
| INT-4094 | Task: add company to adaptive interviews | Open; feature live, core passes | 331, 333, 337, 338, 341 | Prompts on main |
| INT-4086 | Career switchers get old-field topics/scenarios | Reopened | 348, 355 | Yes: planner rules (2b9e945, on main), to port |
| INT-4057 | Length not remembered (Resume Deep Dive; Generate with JD skips the picker) | Reopened | 352 | No |
| INT-4053 | Lobby "3 topics" lists 4 items; "Ran 25 of 10 min"; duration vs timer | Reopened | 348, 355, 331, 351 | No |
| INT-4009 | Topic Feedback clickable while processing (36%) | Reopened | 357 | No |
| INT-4075 | Domain Primers card done count | Reopened (not ours, not re-tested) | — | No |
| INT-4002 | Elevator Pitch "Start with CareerBuddy" | Ready for Test: can't test, option no longer exists (may be obsolete) | — | — |
| INT-4003 | First spoken words clipped | Ready for Test: needs voice | — | — |
| INT-4004 | "Speaking Style" card hover artefact | Ready for Test: card not on CareerBuddy feedback | — | — |
| INT-4016 | Diageo job role cards need reload | Ready for Test: needs career preferences changed | — | — |
| INT-4019, INT-4023 | Case Prep room tooltips, feedback player clipped | Ready for Test: needs a case attempt | — | — |
| INT-4025, INT-3985 | Domain Primers mock audio / history | Ready for Test: primer mock stuck at "Check Hardware" headless | — | — |
| INT-4031 | Two-column resume line picker | Ready for Test: needs a two-column resume | — | — |
| INT-4052 | Voice pause splits an answer | Ready for Test: needs voice | — | — |
| INT-4054 | Second-chance answer under Warm Up | Ready for Test: no second chance occurred | — | — |

## Fixed / Verified on 27 Nov (44)
INT-3996, 4000, 4001, 4005, 4006, 4007, 4015, 4017, 4018, 4020, 4021, 4022, 4024, 4028, 4029, 4030, 4032, 4033, 4034, 4038, 4039, 4044, 4045, 4049, 4051, 4055, 4056, 4058, 4059, 4061, 4062, 4063, 4064, 4065, 4066, 4067, 4084, 4087, 4088, 4089, 4090, 4092, 4093, 4095. Each has a "Re-test 27 Nov" comment with the interview id and evidence.

## Notes for whoever tests next
- Never grant the real microphone or camera to a test browser (`grantPermissions`): it exposed the real webcam and mic in 348, 351, 355 and 357. Use the fake silent mic (an init script replacing getUserMedia).
- Headless playwright windows keep their login when opened with `--persistent --idle-timeout=0` and a saved `state-save` file; restore with `state-load`. Delete the state files after testing.
- Typed answers only: switch to text mode right after Start (the room starts in voice mode, INT-4083).
