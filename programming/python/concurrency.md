# Concurrency


## Coroutine

An asyncio.Event is a true/false flag that coroutines can sleep on. It starts out false and has three main operations:

ways to manipulate an event:
- await event.wait(): if the flag is true, continue immediately. If it's false, sleep until it becomes true.
- event.set(): make the flag true and wake everyone waiting.
- event.clear(): make the flag false again, so later wait() calls sleep.

other keyworkds
- await pause the coroutine that calls await and let other coroutine runs while it is waiting. 

asyncio runs many coroutines on one thread, switching between them only at an await that has to wait. When wait() finds the flag false, it puts a placeholder (a "future") in the event's waiting list and hands control back to the event loop.


```python
import asyncio

async def helper(event):
    print("helper: waiting")
    await event.wait()          # sleeps here
    print("helper: woke up")

async def main():
    event = asyncio.Event()
    task = asyncio.create_task(helper(event))    # helper is not run yet, it runs once await is called in main
    print("main: has control 1")
    await asyncio.sleep(1)      # helper runs, then sleeps
    print("main: setting event to true")
    event.set()                 # flag becomes true, but helper does not unlock yet, it unlocks when await arrest main again in the next line
    print("main: has control 2")
    await task
    print("main: end")

asyncio.run(main())


### output
"""
main: has control 1
helper: waiting
main: setting event to true
main: has control 2
helper: woke up
main: end
"""
```