# TiRTC Python 2.6.0-alpha.18

Download `install.py` and `requirements.txt` from this exact Release into the same directory. Run `python install.py`; the installer checks CPython, architecture and minimum OS/libc before pip selects the hash-pinned wheel. Use `python install.py --check` before integrating the requirements file into an application.

Supported: CPython 3.11+ with the GIL, macOS 11.5+ arm64 and glibc 2.35+ Linux x86_64. Other platforms fail explicitly. Running only `pip -r requirements.txt` on another platform can ignore both markers and does not prove installation.

`import tirtc` stays unchanged. Wheels contain Runtime and third-party licenses. GitHub public downloads need no PAT. A restricted network may mirror these exact files internally after verifying SHA-256.

A library published to PyPI cannot put these direct wheel URLs in its PyPI dependency metadata. Its final application must provide this wheel source; ordinary version-only dependencies do not discover GitHub releases.
