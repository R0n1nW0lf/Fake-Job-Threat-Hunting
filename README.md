# Fake Job Recruitment Threat Hunting and OSINT Investigation

A threat-hunting and open-source intelligence (OSINT) portfolio project documenting the investigation of suspicious and fraudulent cybersecurity job postings encountered during a real job search between September 30 and December 2, 2026.

**Investigator:** Ronald Wolf, SOC analyst candidate

![Investigation verdicts across 24 cases: 3 confirmed scam, 7 likely fake, 14 not verified](verdict-breakdown.svg)

## Purpose

Job seekers, especially entry-level and career-changing candidates, may be attractive targets for suspected information-harvesting schemes. A fraudulent posting could solicit resumes and contact details before anyone questions it; whether any particular posting received or misused applicant information was not independently verified in these investigations. This project applies a structured investigation method to suspicious LinkedIn cybersecurity postings, documents the evidence for each case, correlates indicators across cases, and records what defensive lessons each investigation produced.

Across twenty-four investigations, the outcomes were:

- 3 confirmed scams (1 copied a real employer's job; 2 demanded a bank account, an ID/SSN, and WhatsApp contact by direct message after the application)
- 7 likely fake verdicts (5 impersonation of real businesses, 1 fabricated employer identity, 1 aggregator front whose description presented a real employer that has no such role)
- 14 postings that could not be verified and were skipped without being labelled fraudulent
- 0 applications submitted to 22 of the 24 postings. The exceptions are Case-023 and Case-024, where the application was submitted before the posting was identified — in each case the scam revealed itself only in the poster's follow-up message — and nothing beyond the application itself was shared: no bank account, no ID or SSN, no WhatsApp contact, and no reply was sent

## Investigation Methodology

The investigations follow the investigator's working principle:

> Don't assume. Gather evidence. Question it. Analyze it. Verify the source before trusting it.

Each case is structured with the same loop:

**Observation → Hypothesis → Evidence → Verification → Conclusion → Action Taken**

Within each case, confirmed facts, suspicious indicators, hypotheses, and unverified claims are kept separate. A company or individual is never described as fraudulent beyond what the documented evidence supports, and each case carries an explicit verdict label with a confidence level.

## Tools and Sources Used

- LinkedIn job postings and company pages (public view)
- Public web search, including exact-phrase searches of job description text
- DNS and domain resolution checks on contact and company domains
- Business directories (for confirming a real business exists and what it actually does)
- Employers' official websites and careers pages (cross-referencing whether a role is real)

## Key Findings

- Multiple postings reused the same generic description templates and ran template "sister postings" under the same company name.
- In the strongest cases, the postings impersonated real foreign small businesses, coalitions, or service firms that have no cybersecurity operation and no US presence.
- Listed job posters, where shown, were publicly affiliated with unrelated employers, not with the company named in the posting.
- In Cases 002 and 005, the checked contact domains did not resolve. In Case-006, no website was listed on the company page and no contact email was shown in the posting. In Cases 002, 003, 005, and 006, no corroboration for the advertised role was found outside LinkedIn. Case-001 was different: the genuine role existed at EaglePicher Technologies, while the copy appeared on LinkedIn under the Netrolynx AI name.
- Closure timing and displayed applicant counts varied by case. Case-002 closed approximately 2 hours after going live and displayed 16 applicants at first sighting. Case-006 closed within approximately 7 hours and displayed 26 applicants. Case-003 closed and displayed 26 applicants; its closure interval is Not Verified. Case-007 was still open at its investigation check, under an hour after posting, and displayed 3 applicants; its later closure status is Not Verified. Case-008 was likewise still open at its investigation check, approximately one hour after posting, and displayed 7 applicants; its later closure status is Not Verified. Cases 001, 004, and 005 have applicant counts recorded as Not Verified.
- Two cases (Case-004, Divine Talent, and Case-007, Nexorant LLC) form a distinct second category: unverifiable blind staffing posts. A traceable firm exists in each, but the posting names no end employer and the role has no corroboration anywhere; neither case shows the impersonation indicators behind the stronger verdicts, and neither firm is labelled fraudulent.
- One case showed a LinkedIn company page displaying a placeholder name ("No aplica", Spanish for "not applicable") while its URL slug named a real Mexican law firm. A second, unrelated company's page also displayed the same placeholder. Who controlled either page, and whether any renaming was unauthorized, is Not Verified.
- Case-008 went one step further than impersonation: no LinkedIn company page exists for the advertised employer at all, and no website, business registration, or any other trace of a business under that name could be found anywhere. The employer identity appears fabricated wholesale rather than borrowed.
- Case-009 is the register's first stale-requisition case: the employer (Wrench Group) is real and the posting ran under its own name, but at verification time its own applicant tracking system carried no such opening at all — only an unrelated HVAC technician job — and the listing text matches an approximately 8-month-old mirror under a different title. It is recorded as not verified, not fake: a closed role recirculating through aggregators is a documented possibility, and no impersonation indicator was established.
- Case-010 is the register's sharpest grading call: the advertised employer (Spiralation) is a real Sri Lankan government startup-accelerator program with no US presence and no security-sector activity, the company website listed on its LinkedIn page does not resolve, the poster is publicly an ETL/Informatica developer with no affiliation to the program, and the posting exists only on LinkedIn — the same indicator cluster behind the likely-fake impersonation verdicts in Cases 002, 003, 005, and 006. It is nevertheless recorded as not verified, not likely fake, on the investigator's verdict: the evidence establishes a total employer/job mismatch, but not who created the posting or why.
- Case-011 is a second instance of the Case-009 variant, and the register's first sighting from an aggregator rather than LinkedIn: a RemoteRocketship card advertised a "Security Engineer" role under DISCO's name as fully remote with pay undisclosed, the full description behind a sign-up wall — but DISCO's own careers board, read in full, carries no security-titled role at all, and its standalone Greenhouse board is deactivated. The card could not be corroborated on the employer's own site: stale, mislabeled, or never a live DISCO requisition. It is recorded as not verified, not fake, and DISCO is not labelled fraudulent.
- Cases 012 (V2Soft) and 014 (Blue Mantis) are further instances of the employer-board-absence variant: in both, the advertised role had no presence on the poster's or employer's own careers board at verification time — V2Soft's board listed 150 jobs with no Network Security Engineer, and Blue Mantis's board listed 37 jobs with no Security Analyst L1 — and in both the LinkedIn posting itself had already been removed, so no posting text survives to verify against. Case-012's poster is a staffing firm whose posting named no client employer; Case-014's listing additionally contradicted itself on location. Neither firm is labelled fraudulent.
- Cases 013 (Torentify / Innodata) and 015 (TaskVerse / FetchJobs) are the register's first mislabeled-repost cases: a third-party front republishes a real employer's job under its own name, and the repost misrepresents the work. Case-013's card advertised a full-time remote cybersecurity role, while the named employer's own posting for the matching work describes part-time, project-based AI-training contributor work at $15/hr. Case-015's body paraphrases a real CrowdStrike Systems Engineer II role with its experience requirement and pay stripped out, and the duties are production-systems / SRE work, not cybersecurity analysis. Whether either repost was authorized is Not Verified, and neither poster is labelled fraudulent.
- Case-016 is the register's first unstable-posting case: the employer (KGS Technology Group) is real, but the posting itself changed content under a single LinkedIn ID during verification — a broad multi-level version offering contract-to-hire, then a Junior Analyst version aimed at December 2026 graduates — never appeared on KGS's own careers page (8 roles listed, none matching), never resolved its location, and stated no salary in either version. It is recorded as not verified, not fake: an unstable posting functioning as a graduate-pipeline resume pool, and the content-change-under-a-stable-ID indicator is new to this register.
- Case-017 is TaskVerse again — the same aggregator front as Case-015, now carrying a "Cyber Security Engineer" posting built from a generic template whose company section is swapped boilerplate: the identical title and template under TaskVerse for Germany describes apetito AG, a family-owned food company founded in 1958. The US posting stated it was not currently accepting applications, TaskVerse's own careers page lists no openings (only a "Send Resume" prompt), and no matching role exists on the named employer's (Leidos) own board. It is recorded as not verified, not fake — and it makes TaskVerse a repeat-pattern actor across two cases in this register.
- Case-018 is the register's first brand-page case: the advertised employer ("I'm green bio-based") is not a company at all but Braskem's bioplastic brand page, whose attached employees are all in marketing; Braskem's own job board lists five openings, all chemistry and sales, with no security role; the posting accepted no applications; and the poster is publicly a PhD student in coastal ecosystem economics in Ireland with no tie to Braskem, recruiting, or cybersecurity — the only funnel was direct-messaging him. It is recorded as not verified, not fake, on the same grading discipline as Case-010: a total employer/job mismatch is established, but not who created the posting or why.
- Case-019 is the register's strongest aggregator case, and the first aggregator posting graded likely fake: the card ran under Superworq, a 2–10 person software shop running a bulk job board (89 unrelated postings all dated the same day), while the description presented the role throughout as a Fidelity hire and never named Superworq. No matching role exists on Fidelity's own careers board, the description text exists nowhere else on the web and misdescribes the employer it names (an investment firm described as a bank), and the external apply destination was already expired about an hour after posting. Unlike Cases 015 and 017, where the established facts were mislabeling and an absent opening, here the body itself impersonates a named employer's hiring — which is what carries the stronger verdict. It is still not a confirmed scam: who wrote the posting, and what applicant information sent to the poster is used for, is Not Verified.
- Case-020 is TaskVerse a third time — the same aggregator front as Cases 015 and 017, now retitling a real employer's role across job families: Fortress Information Security's Security Risk Assessor, a third-party risk (TPRM) job, was posted as a "Cyber Security Engineer", with the pay range ($67,832–$94,212) and both stated requirements (at least 2 years of proven experience, Required; Associate degree, Required) stripped out. No role with the advertised title exists on Fortress's own board, and the real role sits as Orlando HQ Remote, Florida, with Michigan eligibility unstated. It is recorded as not verified, not fake: the underlying role is real — what fails is the card itself.
- Case-021 returns to the register's original impersonation pattern (Cases 002, 003, 005, 006): a Junior Cybersecurity Analyst posting, listed Ohio, US remote, under the name of A2G — Alliance Euro-Marocaine de Gériatrie et Gérontologie, a real French loi 1901 geriatrics association (2–10 people, Events Services, Paris) with no US presence, no cybersecurity function, and no website at all — its LinkedIn page's website field is a Google Form. The description is a wholly generic template with nothing specific to that employer, the role is corroborated nowhere, and the posting was removed from LinkedIn within about a day of going live. It is recorded as likely fake / impersonation, not a confirmed scam: no fee or information request was observed, and who created the posting is Not Verified.
- Case-022 is TaskVerse a fourth time — the same aggregator front as Cases 015, 017, and 020, with a fourth technique: copied stale text. A "SOC Analyst" listing carries Optiv Cybersecurity Consultant text (assessments, control reviews, gap findings — no SOC work), no matching live posting exists on Optiv's own careers site, and the apply chain runs LinkedIn → FetchJobs → JobLeads, retitling the role at each hop, inventing a $140,000–$200,000 salary Optiv never published, and ending at a third-party resume upload rather than Optiv. Five further sightings rotating borrowed identities are logged inside the case. It is recorded as not verified, not fake: no harvesting mechanism was observed.
- Case-023 is the register's second confirmed scam, and the first confirmed by direct contact. A Cybersecurity Analyst posting under Gattung (LinkedIn 4493442877, Remote US) was applied to on 2026-11-25; the same day the poster, Inayat Ur Rehman, messaged claiming to hire for a different company, FalconStar Capital, and demanding a valid US bank account "for payment purposes," a valid US ID or Social Security Number, and mandatory WhatsApp contact — no interview, no role details — from a profile in litigation support / legal operations. The funnel matches the Daily REDTeam / ZenSpark pattern documented in the job-watch records on 2026-11-19. No reply was sent and nothing beyond the application itself was shared.
- Case-024 is the register's third confirmed scam, and the funnel's second full repetition. An Information Security Analyst posting under Harbor And Crown Real Estate was applied to on 2026-12-02 (application #109), with two flags recorded at submission — the employer verified only from the LinkedIn posting itself, and a location conflict (header On-site CA against description Remote US). The same afternoon the poster, Dionatan Moraes, messaged claiming to be assisting a different company, Ashforde, with hiring, and demanding a valid US bank account "for payment purposes," a valid US identification or a Social Security Number, and mandatory WhatsApp contact — no experience required, full training provided, no interview, no role details. The funnel matches Case-023 and the Daily REDTeam / ZenSpark pattern exactly. The posting's LinkedIn job ID and the poster's publicly listed affiliation were not recorded and are marked Not Verified. No reply was sent and nothing beyond the application itself was shared.

The evidence supports a shared pattern and playbook across several cases. It does **not** establish that a single actor operates all of them, and this project makes no attribution claim.

## Limitations

- All evidence is point-in-time public data gathered at investigation time. Postings and company pages change or disappear; several postings closed during or shortly after investigation.
- Screenshots were not retained as files. Evidence is preserved as dated investigation notes with source URLs (see `evidence/evidence-register.md` and `evidence/redacted-screenshots/README.md`). For Case-001, the original LinkedIn URL and job ID were recovered from the contemporaneous dated investigation log, and the verdict rests on that log plus the employer-site verification performed on 2026-10-02; no screenshot or side-by-side text-comparison file was preserved.
- Verdicts are analytical assessments based on public evidence, not legal determinations. Fourteen cases (Case-004, Case-007, Case-009, Case-010, Case-011, Case-012, Case-013, Case-014, Case-015, Case-016, Case-017, Case-018, Case-020, and Case-022) are explicitly recorded as unverifiable rather than fake, because the evidence did not support a stronger label.
- Poster names recorded in the case files were publicly displayed on LinkedIn at investigation time and are documented with their publicly listed affiliation only.

## Defensive Recommendations

For job seekers:

- Verify the role on the employer's own website or careers page before applying anywhere else.
- Check that the person who posted the job is actually affiliated with that company.
- Resolve the contact email domain. A dead domain is a strong warning sign.
- Search a distinctive sentence from the description in quotation marks. A real role usually appears in more than one place.
- Treat fast-closing, template-style postings that name no employer in the text as suspect.
- Do not submit personal information to a posting you have not verified.

For platforms and impersonated businesses:

- Monitor for company pages displaying placeholder values and for jobs posted under pages whose industry and location do not match the role.
- Give impersonated businesses a fast reporting and page-recovery path, and alert applicants who already applied when a posting is confirmed fraudulent.

## Repository Structure

```
Fake-Job-Threat-Hunting/
├── README.md
├── verdict-breakdown.svg
├── PROJECT-DESCRIPTION.md
├── investigations/
│   ├── case-001.md
│   ├── case-002.md
│   ├── case-003.md
│   ├── case-004.md
│   ├── case-005.md
│   ├── case-006.md
│   ├── case-007.md
│   ├── case-008.md
│   ├── case-009.md
│   ├── case-010.md
│   ├── case-011.md
│   ├── case-012.md
│   ├── case-013.md
│   ├── case-014.md
│   ├── case-015.md
│   ├── case-016.md
│   ├── case-017.md
│   ├── case-018.md
│   ├── case-019.md
│   ├── case-020.md
│   ├── case-021.md
│   ├── case-022.md
│   ├── case-023.md
│   └── case-024.md
├── evidence/
│   ├── evidence-register.md
│   └── redacted-screenshots/
├── indicators/
│   └── suspicious-listings.csv
├── analysis/
│   ├── correlation-analysis.md
│   ├── social-engineering-techniques.md
│   └── lessons-learned.md
└── reports/
    └── final-investigation-report.md
```

## Responsible Disclosure and Privacy

No suspicious party was contacted by the investigator during these investigations, and no test applications were submitted. In Cases 023 and 024 the poster initiated contact after a genuine application; no reply was sent, and the private messages are documented by their contents in summary, not reproduced in full. No applicant personal information appears in this repository. Identifiable individuals are referenced only where their name and affiliation were publicly displayed on the posting itself, and only as documented evidence. Suspicious behaviour is distinguished from proven fraud throughout.
