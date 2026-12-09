# AppSec Journey

My 12-month plan to become a junior **Application Security (AppSec)** engineer, with a path toward **DevSecOps**.

> Started: `YYYY-MM-DD`
> Goal: be job-ready for a junior AppSec / security role in 12 months.

---

## Why I'm doing this

- Applications are where most real attacks happen, and good AppSec people are still rare.
- I can learn it for free and prove it with public work (write-ups, projects, code).
- I already build apps, so I can use my own code as a lab: break it, then fix it.

## Rules I follow

1. **Practice first, theory enough.** One concept, then try it right away.
2. **One proof per month.** Write-up, project, or certificate. No empty months.
3. **Legal only.** I test only my own apps, local labs, and platforms that allow it (PortSwigger, TryHackMe). Never someone else's site without written permission.
4. **AI is a tutor, not a shortcut.** I try first, ask for hints, and verify answers with official docs.
5. **Missed a session?** Continue. Never double up.

---

## Focus split

| Area | Share | Role |
|---|---|---|
| Web / application security | ~60% | Main goal |
| Building apps (web first) | ~30% | Lab and foundation |
| AI | ~10% | Helper tool |

---

## 12-month roadmap (draft)

**Phase 1: Foundations (Month 1-3)**
- Month 1: How the web works (HTTP, cookies, HTML forms, SQL basics), DevTools, Burp Suite
- Month 2: Build a small web app; learn SQL injection, XSS, access control (IDOR)
- Month 3: Authentication and session issues, Linux basics, intro Python

**Phase 2: Core AppSec (Month 4-6)**
- Month 4: OWASP Top 10 in depth, PortSwigger labs
- Month 5: API security, secure coding, fix vulnerabilities in my own app
- Month 6: Code review basics, first full project: "Vulnerable app → exploited → fixed"

**Phase 3: DevSecOps + Proof (Month 7-9)**
- Month 7: Git workflow, CI/CD basics, automated scanning (dependencies, secrets, SAST)
- Month 8: Docker basics, secure configuration
- Month 9: Entry-level certification prep (decide after checking current prices)

**Phase 4: Job-ready (Month 10-12)**
- Month 10: Second project, CTFs, beginner bug bounty practice (only in-scope programs)
- Month 11: Clean up portfolio, CV, LinkedIn
- Month 12: Apply for junior roles / internships, interview practice

---

## First 30 days

| Week | Focus | Output |
|---|---|---|
| 1 | How the web works: HTTP, cookies, HTML forms, SQL basics, Burp Suite | Notes, ~50 Anki cards, 1 write-up |
| 2 | Build a small web app (login + notes + database) | App on GitHub |
| 3 | SQL injection and XSS: find them, then fix them | 2 write-ups |
| 4 | Access control (IDOR), weak authentication, first TryHackMe room | 2 write-ups, 30-day review |

### Week 1 detail

| Day | Topic |
|---|---|
| 1 | Setup (GitHub, PortSwigger, TryHackMe, Anki), write my goal, first DevTools look |
| 2 | HTTP: request, response, methods |
| 3 | Status codes, headers, cookies |
| 4 | HTML forms |
| 5 | SQL basics (`SELECT`, `WHERE`) |
| 6 | Install Burp Suite Community, intercept a request |
| 7 | Review, first write-up, record a 2-minute explanation |

---

## How I study

**Cycle:** Understand → Practice → Rewrite in my own words → Test myself → Repeat

- **Pomodoro:** 25 min focus, 5 min break
- **Anki** (spaced repetition): 10-15 min daily, 5-10 new cards per day
- **Write-ups** for every lab: goal, steps, what went wrong, what I learned
- **Feynman method:** explain a concept in 2 minutes as if teaching a friend
- **Weekly review:** What can I explain without notes? What is still shaky?

### Language and communication (built into the same sessions)
- Read one short English technical article a day, add 3 new words to Anki
- Write write-ups in simple English
- Speak concepts out loud and record myself weekly

---

## Weekly schedule

| Days | Theory | Practice | Review |
|---|---|---|---|
| Mon-Wed (class day) | Morning | Evening, ~2 hours | 15-20 min Anki |
| Thu, Sat, Sun (work day) | Morning | Afternoon/evening, ~2 hours | Write-up |
| Fri | Light | Afternoon block | Weekly review |

Target: roughly 14-16 study hours per week, 7-8 hours of sleep.

---

## Progress tracker

### Month 1
- [ ] Accounts and tools ready
- [ ] HTTP and cookies understood
- [ ] Burp Suite working
- [ ] 4 write-ups
- [ ] ~150 Anki cards

### Month 2
- [ ] Small web app built
- [ ] SQLi, XSS, IDOR practiced and fixed
- [ ] 4 more write-ups

*(I add more months as I go.)*

---

## Repository structure

```
appsec-journey/
├── README.md        # this plan
├── notes/           # study notes
├── write-ups/       # lab and challenge write-ups
└── projects/        # apps and tools I build
```

---

## Log

| Date | What I did | What I learned / what's next |
|---|---|---|
| `YYYY-MM-DD` | Day 1: setup and goal | |
