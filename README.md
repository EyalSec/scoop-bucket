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

## License

The manifests in this repository are MIT licensed. es-python is licensed under the [EyalSec terms](https://eyalsec.com/legal/terms).
