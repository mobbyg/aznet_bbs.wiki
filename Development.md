# AZNet BBS — Development
---
## Requirements

  * Linux system
  * Python 3.13+
  * No external Python dependencies (Milestone 1)

-----

## Running the Server

<code bash>
python3 run_server.py
</code>

First run will:
  * Create `data/anet.db`
  * Prompt for SysOp password
  * Start telnet listener

Connect with:
<code bash>
telnet localhost 2323
</code>

----

## Development Principles

  * Favor clarity over cleverness
  * Preserve original CNet behavior where practical
  * Comment asyncio code extensively
  * Avoid unnecessary dependencies

----

## Coding Style

  * One responsibility per module
  * Explicit state machines
  * No global state leakage
  * Configuration centralized in `config.py`

----
