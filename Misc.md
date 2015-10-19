Stack+PC make the whole state of a thread (like the PC alone for regexes).

By keeping each threads state in order the priority is implicit.

However making error handling part of priority is not easy. Since priority favors leftmost choices in each alternative (and assuming error is considered the rightmost alternative) then some errors will have higher priority than succesful parses.

At each step when the new thread states are build, instead of having one list, we should have two: one for successes and one for errors.

```
for each state in success-threads:
  if predicate is true then
    push all descendants on the new success-thread
  else
    push current state on the new error-thread
```
