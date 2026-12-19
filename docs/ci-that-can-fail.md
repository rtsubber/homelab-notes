# CI that can actually fail

A test suite that passes when the code is wrong is worse than no test suite,
because it buys false confidence.

This is the pattern I use for any promise that matters.

## The problem

A library that reads financial documents promises it doesn't send them
anywhere. How do you test a *promise about absence*? You can't assert on a
comment. You need to make the bad thing impossible and then prove the code still
works.

## The trap

Install a stub over the socket layer, then run the whole suite inside it:

```python
# tests/run_offline.py
import runpy
import socket

def deny(*args, **kwargs):
    raise AssertionError(f"network access attempted in an offline run: {args!r}")

socket.socket.connect = deny
socket.socket.connect_ex = deny
socket.create_connection = deny
socket.getaddrinfo = deny

runpy.run_path("tests/test_parsing.py", run_name="__main__")
```

Now any test that ever grows a network call fails immediately, and the failure
message names the address it tried to reach.

## Proving the trap works

A trap you never triggered is a trap you don't know works. Point a real call at
it and confirm it fires:

```python
from extractor import build_agent
build_agent().run_sync("hello")   # would reach the model
# AssertionError: network access attempted: (..., ('127.0.0.1', 11434))
```

That output is the evidence. It names the exact socket and port.

## Two more checks in the same spirit

**Assert the URL is loopback.** Cheaper than a socket trap and catches the
regression earlier:

```python
from urllib.parse import urlparse
host = urlparse(DEFAULT_BASE_URL).hostname
assert host in {"127.0.0.1", "localhost", "::1"}
```

**Scan your own source for remote URLs.** A single hardcoded endpoint in one
file is how data leaves. Walk every `.py`, parse every `http(s)://`, and fail if
any host isn't loopback.

## Why this matters more than coverage

Coverage tells you what code ran. It doesn't tell you whether a property held.
The three checks above assert something specific and falsifiable: *this thing
does not talk to the network.* If someone breaks that, CI goes red and says why.

That is the difference between a pipeline that decorates a repo and a pipeline
that protects it.
