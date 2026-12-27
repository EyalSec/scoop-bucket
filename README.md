# EyalSec Scoop bucket

Install es-python, real-time protection (RASP and IAST) for Python, on Windows with [Scoop](https://scoop.sh):

```powershell
scoop bucket add eyalsec https://github.com/EyalSec/scoop-bucket
scoop install es-python
```

Then run your program protected, and open your dashboard already signed in:

```powershell
es-python --conf default app.py
es-python web
```

No sign-up is needed first: the install connects this computer to a new EyalSec account that is yours. The first month is free, with no card.

es-python installs for your user, with no administrator rights.

Guide: [Install es-python with one command](https://eyalsec.com/docs/install-package-manager). Questions: support@eyalsec.com. Security reports: security@eyalsec.com.

## Find EyalSec

[Website](https://eyalsec.com) · [Python security guides](https://eyalsec.com/docs/python-security-guides) · [Live attack demo](https://vp.eyalsec.com) · [YouTube](https://www.youtube.com/@EyalSec) · [LinkedIn](https://www.linkedin.com/company/eyalsec/) · [X](https://x.com/eyalsec) · [Bluesky](https://bsky.app/profile/eyalsec.com) · [DEV](https://dev.to/eyalsec) · [Medium](https://medium.com/@eyalsec_team) · [HackerOne](https://hackerone.com/eyalsec) · [PyPI](https://pypi.org/project/es-python/)

## License

The manifests in this repository are MIT licensed. es-python is licensed under the [EyalSec terms](https://eyalsec.com/legal/terms).
