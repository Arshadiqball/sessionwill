# sessionwill

**The next agent session cannot start until the last one left a will.**

Closing a session writes `WILL.md` with a goal, decisions, and risks. Resume refuses to start when that file is missing or has no goal.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_sessionwill.py
```

## API

`close_session`, `resume_session`

## License

MIT
