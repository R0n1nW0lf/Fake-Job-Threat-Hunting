# Case-022: TaskVerse / Optiv

> **Verdict note:** This is a copied-and-stale case: the poster, TaskVerse, listed a "SOC Analyst" role whose body is Optiv text for a Cybersecurity Consultant position — assessments, control reviews, gap findings, and recommendations, with no SOC monitoring, triage, or incident response anywhere in it. No matching live posting exists on Optiv's own careers site, and the apply chain never reaches Optiv: it runs LinkedIn → FetchJobs → JobLeads, retitling the role at each hop and inventing a salary Optiv never published. TaskVerse is a repeat actor in this register: Cases 015, 017, and 020, each with a different technique (paraphrase, swapped template, retitle). This case adds a fourth: copied stale text with a broken aggregator chain.

## Metadata

| Field | Value |
|---|---|
| Case ID | CASE-022 |
| Investigation date | 2026-11-18 (posting sighted by the job watch in the 2026-11-17 22:00–23:00 EST window; dig directed by the investigator 2026-11-18 ~01:55 EST and completed ~01:58 EST) |
| Job title | SOC Analyst (as listed) |
| Advertised company | TaskVerse (poster); description text is Optiv's |
| Actual business identified | Optiv is a real cybersecurity services company. The posting body is Optiv text for a Cybersecurity Consultant role. Optiv's own careers site lists no live Cybersecurity Consultant posting matching this text at dig time. TaskVerse is a job-board front, not the employer; its LinkedIn website field points to fetchjobs.co. |
| Listing URL | Not recorded in the dig report |
| Job ID | Not recorded in the dig report |
| Listed location | Remote US (as listed) |
| Pay | Not listed on the LinkedIn posting. A downstream aggregator in the apply chain (JobLeads) displayed $140,000 to $200,000 — a figure Optiv never published for this role. |
| Posting date | ~2026-11-17 (sighted in the 22:00–23:00 EST watch window) |
| Closure status | Closed by the investigator's dig verdict on 2026-11-18: fail, copied and stale, not applied |
| Applicant count | Not recorded |
| Application route | LinkedIn → FetchJobs (shows a different role, a Principal Threat Analyst summary) → redirect → JobLeads (retitles the role again, displays the invented $140,000–$200,000 salary) → ends at a JobLeads resume upload and login. The chain never reaches Optiv. |
| Contact domain | TaskVerse's LinkedIn website field points to fetchjobs.co |
| Company website / careers page | Optiv's own careers site was checked at dig time: no live Cybersecurity Consultant posting, and the posting text matches nothing they currently list |
| Verdict | **NOT VERIFIED — COPIED / STALE REPOST, BROKEN AGGREGATOR CHAIN (not proven fake)** |

## Observation

A LinkedIn posting under TaskVerse, titled "SOC Analyst" and listed as Remote US, appeared in the job watch's 2026-11-17 late-evening window. The description under the title did not describe SOC work. The watch held it as unverified — real employer and duties could not be verified from the posting — and surfaced it for the investigator's call. On 2026-11-18 the investigator directed: "Dig TaskVerse SOC."

## Hypothesis

Either a legitimate Optiv SOC role stood behind the TaskVerse listing, or the listing was a repackaged copy of unrelated Optiv text routed through aggregators, following the repeat pattern documented for TaskVerse in Cases 015, 017, and 020. Verification checked the posting body against Optiv's own careers site and followed the full apply chain to its end.

## Evidence

- **Title/body mismatch.** The body under the "SOC Analyst" title is Optiv text for a Cybersecurity Consultant: assessments, control reviews, gap findings, recommendations. No monitoring, no triage, no incident response anywhere in it.
- **No live source posting.** Optiv's own careers site has no live Cybersecurity Consultant posting at dig time; the copied text matches nothing they currently list. The source text is stale.
- **Apply chain breaks at every hop.** LinkedIn sends applicants to FetchJobs, which shows a different role entirely — a Principal Threat Analyst summary. That sends applicants through a redirect to JobLeads, which retitles the role again and invents a $140,000 to $200,000 salary Optiv never published. The chain ends at a JobLeads resume upload and login, never at Optiv.
- **Poster is an aggregator front.** TaskVerse's LinkedIn website field points to fetchjobs.co, and it posted a batch of unrelated roles all at the same time.
- **The underlying real role would not have qualified anyway.** The real Optiv role behind the chain requires 7 to 10 years of experience.
- **Repeat actor.** TaskVerse appears in Cases 015, 017, and 020 with three different repackaging techniques; this case is the fourth documented pattern for the same poster.

## Verification

- Posting review: job watch, 2026-11-17 22:00–23:00 EST window — held unverified, employer and duties not verifiable from the listing.
- Employer-site check: Optiv's own careers site, 2026-11-18 dig — no matching live posting.
- Apply-chain trace: LinkedIn → FetchJobs → JobLeads, followed to the terminal resume-upload/login page, 2026-11-18 dig.
- No application attempted; no personal information sent; no party contacted.

## Conclusion

**Not verified — copied and stale, not applied.** The listing takes a real company's consultant-role text, puts it under a SOC Analyst title the text does not support, and routes applicants through two aggregators that retitle the role and invent pay, ending at a third-party resume upload rather than the employer's own site. Consistent with Cases 015, 017, and 020, what is graded here is the listing and the chain, not Optiv: Optiv is a real company, its text appears to have been copied, and no evidence connects Optiv to this posting. Who operates the chain and what applicant information sent through it is used for are not established, which is why the verdict stops at not verified rather than confirmed scam.

## Action Taken

- Closed on the dig verdict, 2026-11-18. No application and no personal information submitted.
- Drafted as Case-022 on 2026-11-18 and held unpublished pending the investigator's word. Published on 2026-11-27 on the investigator's approval ("Add it"): README, indicators CSV, correlation analysis, evidence register, and final report updated and pushed the same day, in the same batch as Case-023, with the verdict chart regenerated at 23 investigations.

## Re-sighting — 2026-11-18 (same scheme, second posting)

Later the same day (posting sighted ~11:05 EST on LinkedIn, dig directed by the investigator and completed the same afternoon), a second TaskVerse "SOC Analyst" posting appeared: Remote US, pay not listed. The dig verdict was the same — fail, not applied:

- The body under the SOC Analyst title was Optiv Cybersecurity Consultant text again, freshly reworded this time: assessments, control reviews, gap findings, client roadmaps. No alert triage, no SIEM monitoring, no incident response duties.
- The apply chain never reaches Optiv. It runs through FetchJobs and thebigjobsite into JobLeads, which retitles it "Remote Senior Threat Analyst" and attaches the same invented $140,000 to $200,000 salary that appears nowhere on LinkedIn or Optiv's own board.
- The real Optiv role behind the chain is Principal Threat Analyst, requiring 7 to 10 years of experience. The advertised role does not exist on Optiv's own board.

One posting family, three different titles across the chain (SOC Analyst → Cybersecurity Consultant → Remote Senior Threat Analyst). This re-sighting is logged inside Case-022 rather than as a separate case, per the no-duplicates rule: it is the same poster, the same copied Optiv text, and the same aggregator chain documented above.

A third sighting followed on 2026-11-19 (LinkedIn job 4492455524, "SOC Analyst", Remote US, pay not listed; dig directed by the investigator and completed the same morning). Same verdict, fail, not applied. The description was again Optiv Cybersecurity Consultant text with no SOC duties. The apply chain ran LinkedIn → FetchJobs → JobLeads, retitled "Remote Senior Threat Analyst - 24/7 SOC" with the same unverified $140,000 to $200,000 range. The real Optiv role remains Principal Threat Analyst (req 2026-14118, 7 to 10 years). TaskVerse's own site is a paid-task sign-up page with no careers page and no SOC Analyst listing.

A fourth sighting the same morning (LinkedIn job 4492458171, "Cyber Security Engineer", Remote US, pay not listed; dig directed by the investigator, completed 2026-11-19). Same verdict, fail, not applied, but a new borrowed identity: the description was generic Honeywell boilerplate matching no specific Honeywell role (an exact-phrase search found the text nowhere else). The chain ran LinkedIn → FetchJobs (retitled "Senior Cyber Security Architect & Engineer", employer now Honeywell) → thebigjobsite → a Lensa search page showing an estimated $96,000 to $117,000, and died at a Lensa human-verification gate. The real Honeywell role behind the downstream text is Advanced Cyber Security Architect/Engineer (Job ID 158819, Charlotte NC / Washington DC, $144,000 to $200,000, 3+ years plus CMMC experience) — different title, location, pay, and requirements, and the chain never reaches it. Notable: TaskVerse's own LinkedIn About page lists its website as fetchjobs.co, tying the poster directly to the aggregator in its own chains. A separate aggregator (DontApply.Club) carries the same "Cyber Security Engineer — Taskverse" title with a third company's text (Visa), posted a month earlier.

A fifth sighting followed on 2026-11-19 (LinkedIn job 4492754971, "SOC Analyst", Remote US, pay not listed; dig directed by the investigator on 2026-11-20 and completed the same morning). Same verdict, fail, not applied, and a third borrowed identity: the body is a generic template (About The Company / About The Role / Qualifications / Responsibilities / Benefits / Equal Opportunity) with SOClogix, Inc. named throughout — no pay, no req ID, no shift or location specifics. The real SOClogix role is SOC Analyst I (Security Operations, Remote US / Catonsville, MD, full-time shift-based, $55K–$75K DOE, MITRE ATT&CK and Python/PowerShell/Bash scripting content) — specifics the TaskVerse version strips out; the investigator had already applied to the genuine SOClogix role directly, so the posting would also have been a duplicate. The apply route again terminates at FetchJobs (per a DirectJobHub listing for this exact posting: "apply on fetchjobs.co") and never reaches any employer. TaskVerse still has no careers page of its own, and its other live postings show the same name-rotation pattern.

A sixth sighting followed on 2026-11-20 (LinkedIn job 4492940709, "SOC Analyst", Remote US, pay not listed; dig directed by the investigator and completed the same day). Same verdict, fail, not applied, and a fourth borrowed identity: Binary Defense. The body names Binary Defense with the requirements stripped (no years or certifications listed) and responses managed off LinkedIn by TaskVerse. Binary Defense's own careers board (Paylocity), checked live on 2026-11-20, lists only three open roles — Senior Manager of Revenue Operations, Splunk Security Engineer, and Account Executive — with no SOC Analyst posting of any tier. The genuine Binary Defense role behind the name is Tier 1 SOC Analyst (Remote US, Bachelor's plus 1+ years Security Operations, Cyber Kill Chain and MITRE ATT&CK duties), which the investigator had already applied to directly through Binary Defense's own portal at the start of the hunt — so the posting would also have been a duplicate. The apply route again terminates at FetchJobs and never reaches Binary Defense's portal. Telescoped's company profile describes TaskVerse as a gig-task marketplace of part-time freelancers paid per task, not a company staffing a SOC.

## Indicators

- SOC Analyst title over a body describing a different role (Cybersecurity Consultant: assessments, control reviews, gap findings)
- Posting body copied from a real company (Optiv) with no matching live posting on that company's own careers site
- Apply chain routed through aggregators (FetchJobs, JobLeads) instead of the employer, retitling the role at each hop
- Salary invented downstream ($140,000–$200,000 at JobLeads) that the named company never published
- Chain terminates at a third-party resume upload and login, never at the employer
- Poster's LinkedIn website field points to an aggregator domain (fetchjobs.co); batch posting of unrelated roles at the same time
- Repeat poster across Cases 015, 017, and 020, with a different repackaging technique each time

## Indicators Absent (why the verdict stops at not verified)

- No fee, payment, banking, or document request was observed in the posting text or the chain as traced
- No direct contact with any poster was made or tested
- The named company (Optiv) is real; only the posting's connection to it fails

## Sources

- Job watch held-posting report and dig verdict delivered to the investigator in the main chat, 2026-11-18 (~01:37 EST held report; ~01:58 EST dig verdict)
- Daily SOC job watch tracking entries, 2026-11-18: "11pm job scan — 2 unverified postings for your call" and "TaskVerse SOC dig failed"
- Optiv careers site check and FetchJobs / JobLeads chain trace, as reported by the 2026-11-18 dig (original posting URL and LinkedIn job ID were not recorded in the dig report and are marked Not Recorded above rather than reconstructed)
