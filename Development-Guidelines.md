This page contains a structured overview of the process of a developer looking for something to do, and doing that thing.

## Look for something to start working on
It may be useful to look at the current list of issues. Especially look at the current project that is worked on.

The next-up column should contain some tasks that need to be done. If no tasks are there, you may consult another developer to look for something interesting to do.

## Claim the issue
As soon as you've found an issue, assign it to yourself. Also, on the issue tracker board, move it to work in progress.

## Create a new branch
Press the button create branch. This will automatically give it the correct form.
Should you, for some inexplicable reason, want to make the branch yourself, abide by the following formatting:
ISSUE_NUMBER-DESCRIPTION_WITH_UNDERSCORES.
Example:

41-no_longer-catches_fire

## Program the actual feature
Please follow the following base rules:
1. Write understandable code. Writing code in as few lines as possible is fun, but not nice for long-term stable code.
2. Document parts that are hard, but don't overdo it.
3. Write unit tests for any parts that can be automatically tested.

## Create a merge request
A merge request should describe what issue it's solving. That can simply be a reference to it. 

## Get peer reviewing
Get someone else to look at said merge-request, and fix problems that person finds.

A reviewer should check:
1. Code quality
2. If the logic is sound (and doesn't have vital problems)
3. The quality of the tests
4. If the code fixes the issue
5. If the code doesn't contain code not needed to fix the issue.
6. The code doesn't break existing functionality

Simply put, test both the code, and the running software. Remember that few things break applications more effectively than trivial fixes.

## Peer reviewer merges in code
The peer reviewer should merge in the code as  soon as the reviewer thinks it's OK. Of course, a reviewer shouldn't merge in things that the reviewer doesn't understand.

Also, the peer reviewer should close the ticket.