# github-runner

Runs GitHub Actions jobs under an account of its own, with a runner for each
repository. For Debian 13 on x86_64 with `docker-ce` already installed from Docker's own repository.
The role stops if it isn't. Includes:

- An account with no password, no admin rights and a private home
- Rootless Docker for that account, apart from the system's Docker
- A firewall for that account only: jobs reach the internet, but not the home network, Tailscale or
  the machine's own services. The runner doesn't start without it
- Go and the Android SDK in its home, and OpenJDK 21
- GitHub's runner as a service, in `~/runners/OWNER_NAME`. It only makes outgoing connections, and updates itself

**Only for private repositories:** with a public one, strangers can try to run their code on the
machine. The role refuses a public one, and every job starts by checking again. If the repository has
become public, the job is killed and the runner stops until the next restart, when it checks again at
the first job. If GitHub can't be asked, only the job is killed.

## Run it

Get a registration token, which works for an hour:

```bash
gh api -X POST repos/OWNER/NAME/actions/runners/registration-token -q .token
```

The playbook asks for the machine, account, runner name, repository and token:

```bash
ansible-playbook playbooks/setup-github-runner.yml --ask-become-pass
```

Add `--check --diff` to preview. On a new machine that shows only the account and packages, as the
rest needs the account. Run it again at any time; the token can then be left empty.

## Add another repository

Run it again with the same account, the other repository and a token from that one. The runners
share the account, its tools and its Docker, so a job from one repository can read what the others
keep there.

## Remove it

One repository's runner:

```bash
ansible-playbook playbooks/setup-github-runner.yml --ask-become-pass -e github_runner_state=absent
```

The account, everything in its home and all its runners:

```bash
ansible-playbook playbooks/setup-github-runner.yml --ask-become-pass -e github_runner_state=purged
```

Then remove the runner in each repository's settings on GitHub, under Actions, Runners.
