# Reading List and Reflections

What I read and what I took from it, newest first.

## 2026-12-30

### [Giving Coding Agents Their Own GitHub Identity](https://www.alexghr.me/blog/coding-agent-identity) — alexghr.me

This seems like a fun setup, where your bot is a separate contributor so that you and your agents can truly collaborate as a team. The developer set the agents up with their own GitHub account and SSH key, so teammates can see who pushed a branch or opened a PR.

Currently, my agents push and use GitHub with the same account as mine, which is okay but definitely gets confusing in time. This could be a valid addition in the future.

Interesting, I should check out the author's harness setup here: https://github.com/alexghr/pact

## 2026-12-29

### [I have 10 computers at home and I'm still short on compute](https://www.nijho.lt/post/home-compute/) — Bas Nijholt

The interesting part of this article is that running the agents is not what causes the compute bottleneck, which is worth noticing for down the road. Nijholt has 15 to 40 coding sessions going at once, and the agents themselves are light because they mostly stream HTTP requests. What fills up a machine is the CPU and RAM used for executing, compiling and testing the code they write.

My second takeaway is the way he handled it. Instead of spreading the agents across machines, he gives them SSH access to his other computers. Before a heavy job, an agent checks which computer has room and runs the job there:

> To test a change on another computer, the agent pushes its branch and sends over the exact full commit ID. The other computer fetches that commit, creates a temporary worktree, runs the test and removes the worktree on exit.
