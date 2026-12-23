# Step 00: setup and readiness

## Checks

| Check | Passed? | What I read |
| --- | --- | --- |
| Claude | | |
| Working with my project's coordinator | | |

## Route

Route chosen (free or professional):

## What Claude can do in this project

Answer from a claude.ai Project chat, 22 December 2026.

| Capability | Answer | How Claude knew |
| --- | --- | --- |
| Read my folder | No. It could read only the zip I uploaded. | It listed the zip's contents. It had no tool connecting to my computer. |
| Write to my folder | No. It can make files for me to download. | The uploads area was mounted read-only. Other sandbox folders were flagged writable, not tested at the time. |
| Run terminal commands | Yes, in its sandbox only, not on my machine. | The commands ran. |
| Run git | Yes, in the sandbox (version 2.43.0). | Observed. No Git data was found in the zip. |
| Read my GitHub repository | Possibly, if public. Not if private, as things stood. | GitHub was on the allowed network list. Not tested, as no repository address was given. A test request to GitHub's API returned 403 with the anonymous limit at zero. |
| Write to my GitHub repository | No. | No token variables, global Git settings or SSH keys found, no `gh` tool, and no GitHub connector loaded. |

Claim I checked against the project's settings:

## Reflection

**What I learned**

I learned how to setup github, Cloude desktop and create repo

**What was hard and how I got past it**

github. by following instructions. setup was hard.

**What I will learn next on my own**

i will learn to creat projects in claude
