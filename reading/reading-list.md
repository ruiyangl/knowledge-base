# Reading List and Reflections

What I read and what I took from it, newest first.

## 2026-12-31

### [Descartes on Solo Vibing a Massive Project](https://www.nijho.lt/post/descartes-on-solo-vibing/) — Bas Nijholt

This is super interesting. Now you can basically start your own software company, and you don't even need a plan! Bas Nijholt spent 18 months building MindRoom, a chat app for people and AI agents, mostly alone and without a roadmap. He uses it almost every hour he is on his computer or phone, so whatever he is struggling with becomes the next thing to fix:

> I do it the other way around. I use the thing, something bugs me, I fix it, and the fix shows me the next thing. After thousands of those steps, I’ve ended up somewhere I couldn’t have planned.

This works because you don't have to align the teams. I mean, now the team is the agents, and you can steer them and move them however you want, and there will be no complaints. You can experiment and cut out a whole experiment with no problem. Time to be nimble!

And since building features and prototyping are so fast, you can experiment with any feature and ship it to customers as a live experiment. A typical fix takes Nijholt about 15 minutes of his own time, not counting the waiting.

The real moat is now in 1. model and 2. compute. That's it. Any moat from features, customers and so on will melt.

It is recognized, though, that this might not scale to a large user base. This method seems best for building something for personal use.

The author thinks tickets are not useful since the build is so quick now. I still think tickets have their place in putting down ideas for agents to asynchronously pick up.

Very interesting point about backwards compatibility:

> I don’t want anybody’s database to break. But I don’t mind changes that you have to sort out in your own config, because I assume AI agents mostly do that for you anyway.

Moving forward, we don't need people to read the patch notes anymore, agents can figure it out. So make good choices and let the user's agents do the work on their own. Interestingly, though, this will even phase out the developers even faster.

You also want to make the code as simple and human-understandable as possible, because now the engineer is the bottleneck. No complex process, less inheritance, low complexity (where the Python complexity module comes in), keep the abstraction to a minimum. This helps with testing as well. Agents can now run fast verifications.

What is scarce now is probably ideas and knowing what to do next. That is business, not engineering.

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
