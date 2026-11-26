# Spellbee.org Helper

If you get stuck on some words, then this tool can assist you.

## Running

**Deployed on nuc** from `~/services/spelling-bee-solver`, which builds from this repo. To
rebuild and redeploy after a change: `cd ~/services/spelling-bee-solver && docker compose up -d --build`.
Don't also run the compose file below, or the two containers clash.

For local development:

    docker compose up --build