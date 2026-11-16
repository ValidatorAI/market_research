# market_research — Hermes profile distribution

Generated 2026-11-16T16:27:54+03:30 from /home/siavash/.hermes/profiles/market_research by to-profile-dist.sh.

Install on any machine:
    hermes profile install <this-repo-git-url>
    cp ~/.hermes/profiles/market_research/.env.EXAMPLE ~/.hermes/profiles/market_research/.env   # fill keys, chmod 600
    hermes -p market_research chat -Q -q "reply with exactly: PROFILE-OK"

Iterate: edit the files here, bump version in distribution.yaml, push; then on each machine:
    hermes profile update market_research
User data (memories, sessions, .env, auth) is never overwritten by updates;
config.yaml is preserved unless --force-config.
