# I built an assistant that answers one question a revenue analyst gets every quarter

## What the job needed

I chose a data analyst role on the revenue management team at Public Storage, the largest
self-storage company in the U.S. One piece of that work comes back every three months: when the
companies file their quarterly results, someone has to pull the revenue figures for Public
Storage and its main competitors, work out how much each one grew, and line them up side by
side. A manager reads that comparison and decides what to ask the team and what to bring to
leadership.

It's a good job to hand to a computer. The question repeats every quarter, the numbers are
public, and a wrong number in front of a manager is costly. So I set out to build something that
does the repeated part and can prove its numbers are right.

## What I built

You open a web page, enter a password, and type a question, such as "How did Public Storage's
revenue change compared with the same quarter last year?" A few seconds later the page answers:
**Q3 2026, up 11.61%.** It also warns you when the companies' latest quarters don't line up.

Behind the page, three pieces work together:

- **The data** is the companies' official quarterly filings, which are public government records.
- **A calculator** that I wrote does every piece of math. The AI never does arithmetic itself.
- **An AI assistant** reads the question, decides which comparison to ask the calculator for,
  and writes the answer in plain English. It turns down anything outside the job, such as
  predicting next quarter or advising on prices.

Every morning at 6 AM, a second part of the system writes the full peer comparison on its own,
and the page shows when it last ran.

It all runs on Amazon's cloud, behind a password. The data sits in storage that the app can
**read but not change**. I tested that on purpose: when the app tried to save a file there, it
was refused, which is exactly what I wanted.

```mermaid
flowchart LR
    P["You type a question<br/>on the page"] --> A["AI assistant<br/>picks the comparison"]
    A --> C["Calculator<br/>does the math"]
    C --> D[("Official quarterly filings<br/>read-only storage on Amazon's cloud")]
    C --> A
    A --> R["Plain-English answer,<br/>with the quarter it covers"]
```

## How I know it works

Before the AI saw anything, I worked out the answers to five test questions myself, using code on
the same data. For example: of the four companies, three grew their revenue year over year, and
the one that shrank was National Storage Affiliates, down 1.57%. One of the five questions is a
request the assistant should refuse, a forecast, to check that it says no.

Then I ran the assistant against all five questions, five separate times, and kept every result.
It refused the forecast every time, and two of the runs got all five right.

The failure I learned the most from: on one question, the assistant got the **right number**,
7.96 points, but got there the wrong way. Instead of using the calculator built for that
comparison, it subtracted two numbers itself, in three of the five runs. The answer matched, so a
quick glance would call it a pass. But an assistant that skips the tool it was given can be
wrong next time without anyone noticing, so my tests check how it got the answer, not only what
it said. That's the next thing I'd fix.

## What I'd tell a manager

The assistant gives the quarterly comparison in seconds, shows which quarter each number covers,
and only uses numbers a calculator produced from the official filings. The live version is at
agent.kenwinsor.xyz. It's behind a password, and I'm happy to share access on request.
