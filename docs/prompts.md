# Prompts for learning with AI

The basics change slowly, but AI security changes fast. Use these prompts to keep the lists up to date and to turn reading into practice. Replace the parts in brackets.

AI can invent links and present old material as new, so open every link yourself before you add it. Do not paste passwords, keys or your employer's code.

## Refresh the material

Use an AI with web search. Run it every 3 months for AI security and once a year for the basics.

```text
Here is my study plan for [topic]: [paste the page's raw Markdown, or its link].
Today is [date]. Search the web and check it.
1. Open every link, 15 at a time, and tell me which are left. List all that are dead, moved or replaced by a newer edition.
2. Find important new material since [last check date]. Prefer universities, standards bodies (NIST, OWASP), original papers and official company posts over blogs.
3. For each suggestion give the title, link, publication date, what it replaces or adds, and why it matters.
Only include pages you opened. If you could not open or date something, say so.
Suggest at most 5 additions. Do not rewrite the plan.
If I pasted text without links, stop and ask me for the raw Markdown.
```

## Learn a topic

```text
Teach me [topic, e.g. week 5: cross-site scripting] using this source: [link or pasted text].
My level: [e.g. backend developer, new to security]. I have [2 hours].
First ask me 3 questions to find what I already know.
Then explain one idea at a time with a small example, and check I understood before moving on.
Tell me when something comes from your own knowledge and not the source.
End with one hands-on task in a lab named in my source, or on my own machine. Never suggest testing a system I do not own.
Give hints, not the solution, until I ask.
```

## Test yourself

```text
Test me on [topic]. Ask 10 questions, one at a time, from easy to hard.
Include 3 where I must find the flaw in code or a design.
Do not show answers until I reply. Score each answer and explain what I missed.
At the end, list my 3 weakest points and which week of my plan to repeat: [paste the week table].
```
