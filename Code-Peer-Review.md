## Peer review process

After writing some code (be it in the form of a new feature, or bug fix), it must go through a vetting process by the Adapt collaborators before it is incorporated in the collaborator-maintained codebases:

1. Code is submitted for review as a pull request.
2. Code is reviewed by peers with any discussion taking place in public, on the PR page itself.
3. Peers post their assessment of the code on the PR page with any of the following: -1, +1, +2. 
4. Code is merged after the required +1s are received.

The process is governed by these rules:
* The developer who submits the PR is not allowed to cast a +1.
* If a commit is added to the PR, any +1s given so far are invalidated. (Someone adds strikethrough/some visual indication that previous +1s are now void.) Everyone must post their assessment/+1 after reviewing the commit.
* **For code to be merged, a minimum of three +1s is required. Of the three, at least two +1s must have come from a core team member.**  
* The person who merges must also post their +1 prior to merging.
* Any concerns signaled by a -1 warrant careful consideration, but no one has veto rights. 

###Review Scoring###
Use the following scores to indicate these assumptions:  
<dl>
<dt>-1:</dt>
<dd>- You understand the intentions of the submitter.<br /> 
- You accept the implementation of the PR.<br />
- You don’t forsee any issues with the proposed changes.<br />
- A +1 does not assume that you have personally tested the code.</dd>
<dd>- You understand the intentions of the submitter.<br /> 
- You accept the implementation of the PR.<br />
- You don’t forsee any issues with the proposed changes.<br />
- A +1 does not assume that you have personally tested the code.</dd>
<dt>+1:</dt>
<dd>- You understand the intentions of the submitter.<br /> 
- You accept the implementation of the PR.<br />
- You don’t forsee any issues with the proposed changes.<br />
- A +1 does not assume that you have personally tested the code.</dd>
<dt>+2:</dt>
<dd>- You have tested the code and confirm it to be working.<br />
- It does not count as two +1s.</dd>
</dl>

Developers may also give a ’+2’ to a PR. This does not count as two +1s(?), but rather signifies that you have tested the code and confirm it to be working.
The merger must also state their +1 in a comment, we do not assume that a merger has read through the code themselves prior to merging.
A -1 means...
Any new functionality/feature requests discovered during an existing PR must be separated into new issues/PRs.
References

SmartBear: 11 Best Practices for Peer Code Review