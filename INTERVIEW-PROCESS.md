# How the Loop Runs

[English](INTERVIEW-PROCESS.md) · [中文](INTERVIEW-PROCESS.zh.md)

> [!NOTE]
> This page collects the patterns that recur across publicly shared interview accounts. It is not an official
> description of any hiring process, nothing here is guaranteed, and teams differ from one another. Treat it as
> a map of what to expect, and let your recruiter's own instructions override anything written here. Where
> OpenAI's own prep material states something, the page says so.
> Last reviewed against community reports from October 2026.

## Getting an interview

Most accounts start one of four ways, in rough order of how often they come up: a recruiter reaches out (often
on LinkedIn); a referral from someone inside, including people met at events rather than old colleagues; an
outside recruiting agency; or an ordinary application through the careers site. For experienced hires an online
assessment is rarely mentioned — the recruiter conversation usually leads straight to the technical rounds.

New-grad full-time software roles are the exception, and some accounts describe interns taking a similar assessment
in the spring. It is four independent, automatically graded problems at LeetCode easy-to-medium level; a typical set
has one plain implementation problem, one string or grid simulation, one graph or BFS problem and one dynamic
programming problem. Recent accounts name CoderPad as the platform. No account gives a time limit, so go by the
invitation email. The same problem turns up next to different ones from candidate to candidate, which looks like
drawing from a pool, so prepare the four patterns rather than one particular set; a few of these problems have also
been reported in phone screens. Practice sets: [one](online-assessment/p2-new-grad-online-assessment/README.md),
[two](online-assessment/p3-new-grad-online-assessment-2/README.md),
[three](online-assessment/p3-new-grad-online-assessment-3/README.md); [online-assessment/](online-assessment/README.md)
has the rest.

Two practical notes. Candidates who rescheduled several times report the process being dropped, so treat the
first slot you accept as the one you will take. The schedule can also move from the company's side: some loops
were rescheduled again and again, with a different interviewer each time and twelve to thirty-six hours'
notice. And the recruiter conversation is a good moment to ask which
level your background is being calibrated at; people who asked got an answer, and level mismatches are a common
reason a loop ends late rather than early.

## The shape of the loop

| Stage | Typical shape |
| --- | --- |
| Recruiter screen | About half an hour. Background, why this company, which kind of work you want, compensation expectations, timeline, location. A few people report being turned down at this stage. |
| Phone screens | Two rounds of about an hour, one coding and one system design, most often back to back on the same day. Some loops split them across two days; a few report a single 75-minute coding round instead. Research loops vary the most: general coding and ML coding back to back, two rounds of each, or a single 75-minute coding round, sometimes with an ML debugging or ML system design round added. Some research orgs swap a general coding round for a 75-minute maths and reasoning round. |
| Hiring-manager screen | In many loops, a 15–30 minute call soon after the phone screens: the team, your projects, one or two behavioral questions. The tone is relaxed, but it is a gate, and some loops end there. |
| Virtual onsite | Four to six rounds: coding, system design, behavioral, a technical deep dive presented from your own slides, and a hiring-manager conversation. Many loops add a separate cross-functional round, and some a deep dive on the team's own domain (infrastructure, say) with a team member, occasionally held before the onsite. ML-leaning roles add a 60–75 minute ML coding round in a notebook. The rounds may be spread over two or more days, and at least one research org ran the onsite in person. |
| Team match | Where the loop was not run by one specific team, a hiring-manager conversation decides the team afterwards. Loops opened by a single team usually skip this. Even after a pass, a full team can mean a new match that takes weeks, and some research candidates waited months. |
| References | Usually two, one of them a manager; former colleagues are fine. Requested after the onsite, typically once positive feedback arrives one to three working days later. |
| Offer | After the hiring committee come two or three further approvals, and the last can still fail after references (a weak deep dive was the reason given once). When it goes through, the offer has followed the references within a day to about a week. Level is decided at the end, and several accounts describe it being set by the behavioral and deep-dive rounds rather than by the coding ones. |

Waiting times vary widely. Results after a phone screen are often back within one to four working days — a few
people heard the same evening — but two-week gaps also happen. The step most likely to stall is the one between
passing the phone screens and being scheduled for the onsite, where headcount decisions can add weeks. A
company-wide break of about a week in early summer has also added delay.

**Extra rounds** are common enough to plan for. After the phone screens, a weak coding round next to a strong
design round has led to one more coding round, and a design round with too little signal to a second design
round. Since around August 2026, a number of candidates were also asked for one extra round after the onsite,
described only as an additional coding or architecture interview, and its topic was not always one they had been
told to prepare. Now and then, when a deadline is close, the phone screens and the onsite are instead **merged
into one block** (two coding rounds, design, a project presentation and the hiring manager) and decided together.

## What each round asks for

| Round | Usual length | What it is looking for | Where to practise here |
| --- | --- | --- | --- |
| Coding | 60 min, sometimes 75 | Working code, quickly, on a practical problem with several parts that build on each other. Speed and correctness count for more than polish. OpenAI's own prep material says it does not test memorised classical algorithms, design patterns or OOP theory, nor building complex data structures from scratch; it does expect unit tests you write unprompted, debugging by printing and reading your code, and a simple correct version before any optimisation. | The [coding problems](README.md#problems) |
| ML coding | 60–75 min | Per OpenAI's own prep material: implementing and debugging ML code, mathematical coding with vectors and matrices, and dataset analysis, in Python with NumPy and PyTorch. Topics include transformers and MLPs, backpropagation and autograd, basic probability and statistics, data quality (judging and cleaning labels) and evaluation strategy. Expect to reason aloud about shapes, gradients and numerical stability. | The ML-flavoured coding problems |
| Maths and reasoning | 60–75 min | Probability puzzles (building and analysing distributions, basic inequalities), whiteboard-style reasoning and light coding in NumPy, including plots. Diagrams go on paper held up to the camera or on a shared whiteboard. OpenAI's own prep material says no ML preparation is needed, but basic data structures and algorithms are fair game. | [Restart strategies](coding/math/p2-re-restart-strategy-math/README.md), [lighthouse beams](coding/math/p4-re-cauchy-lighthouse/README.md) |
| System design | 60 min | Requirements, estimates, data model and API, an architecture, then two or three deep dives. Recent loops lean towards AI infrastructure and towards device or job scheduling. | The [system design problems](README.md#problems) |
| Technical deep dive | 45–60 min | One past project of yours, presented from slides, with a senior interviewer pushing on decisions, trade-offs and measured impact. Technical depth is what is judged; feature work without hard engineering has been called shallow. Recruiters ask for up to 10–12 slides, yet interruptions mean three or four often get covered, so put the depth first. Research orgs ask for a research talk instead. | [Technical deep dive](behavioral/technical-deep-dive/README.md) |
| Cross-functional | About 30 min | Working with product managers and other non-engineers, usually with one of them as interviewer: a project that slipped, a disagreement with a PM, something you pushed through across teams. | [Cross-functional collaboration](behavioral/hiring-manager-why-openai/README.md#cross-functional-collaboration) |
| Behavioral / hiring manager | 15–30 min as a gate, often 45 on the onsite | Ownership, conflict, cross-functional work, why this company, and your views on AGI and safety. Questions are often drawn at random from a shared bank, so five or six well-prepared stories cover most of them. | [Hiring manager round](behavioral/hiring-manager-why-openai/README.md) |

## How problems are handed out

Several conventions come up in report after report, and they change how you should practise.

**Parts are released one at a time.** A coding problem arrives as a first part only; the next part appears once
the current one passes its tests, and your code carries over. Finishing the early parts quickly is what buys
time for the later ones, and reworking your design halfway through is expensive.

**Tests may or may not be provided.** Some problems come with hidden or visible test cases that your code has to
pass; others come with nothing and you are expected to write your own, or to walk through your code out loud.
Both happen often enough that you should be ready for either. When tests are provided, all of them usually
have to pass, and starter code or helper functions often come with them. Code that does not run counts against
you even in an open-ended refactoring problem, so keep it runnable at every step. An interviewer may also hand
you the very problem you solved in an earlier round; say so straight away and a replacement is found.

**The environment is a shared editor plus a video call**, most often CoderPad and Google Meet, with a
whiteboard tool such as Excalidraw for design rounds. Output and logs land at the bottom of the editor pane,
which is easy to miss while debugging. Any language is usually allowed, and Python is the common choice; people
who used more verbose languages report running out of time. AI coding assistants are not allowed, and at least
one loop asked for editor autocomplete to be turned off; looking up documentation with a web search (a pandas
call, a big-integer API) is usually fine. OpenAI's own prep material adds two points: CoderPad offers the standard
library only, so practise general coding without third-party packages; and ML rounds use a shared notebook that
needs a Google account. Log in to both and test screen sharing beforehand.

**The prompt you get in advance varies.** Some recruiters send a detailed note (one named the Python threading
primitives worth reviewing, and said the standard library documentation would be available during the
interview), some send a generic description, and some send nothing. A few people report a prompt that did not
match the problem they were given. Prepare for the round type, not for the prompt.

## What gets you through

Across accounts, the same few things separate the people who pass from the people who do not.

Passing every round is not always enough. Several recruiters have explained that the hiring committee wants one
or two rounds rated a strong hire, and a loop that is solid everywhere but strong nowhere often ends as a
close-call rejection. Aim to stand out somewhere, for example by finishing every part of a coding problem or with
a deep dive that holds up under pressure.

Finish the early parts fast and correctly; a small bug in part one costs the follow-ups. State the ambiguities
you see before coding, and pick a rule rather than waiting to be told. Watch for constraints stated once and
never repeated — one candidate was failed for state that grew with the number of keys seen, which the problem
statement had mentioned in a single sentence. In design rounds, the failure mode is usually being drawn deep
into one topic and running out of time for the rest, so keep an eye on the clock yourself. And prepare the
non-technical rounds as seriously as the technical ones: they are the rounds most often described as deciding
the level of the offer.

Not every outcome is about you. Several accounts describe a loop that went well ending in no offer because the
team lost its headcount, or because the match with the team was wrong from the start.

## If it does not work out

The most commonly reported cooling-off period is about twelve months, though not every account agrees — one
candidate was told there was no cooling-off period and to apply to a different team, another was told the
limit was on how many roles you may apply to in a window, and six months is the other figure recruiters give.
Candidates judged borderline were told some rounds might be skipped on a later attempt. Ask your recruiter rather than relying on any of this.

## Preparing with this repository

Pick the track for your role in the [roadmap](ROADMAP.md) and work down it. Practise coding problems part by
part under a timer, since that is how they arrive. For design rounds, talk through the whole prompt in an hour
before opening the reference solution. Start the deep-dive slides and the behavioral stories early: they take
longer to get right than any single coding problem, and they are worth the most at the end.
