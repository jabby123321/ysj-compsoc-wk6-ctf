# jabby123321/ysj-compsoc-wk6-ctf

This repository is a [ctfcli](https://github.com/CTFd/ctfcli) project holding
the challenges for the CTFd instance at https://ctf.josephstevens.uk.

Challenges pushed to the default branch are synced to CTFd automatically by
the bundled CI pipeline.

## Getting started

```
pip install ctfcli
git clone <this repository>
ctf challenge new mychallenge
# edit mychallenge/challenge.yml, then register it:
ctf challenge add mychallenge
git add . && git commit -m "Add mychallenge" && git push
```

To work against the CTFd instance locally, set the CTFCLI_ACCESS_TOKEN
environment variable to an admin access token (Settings -> Access Tokens).
