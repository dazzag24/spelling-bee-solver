# Spellbee.org Helper

If you get stuck on some words, then this tool can assist you.

## Running

**If you deploy it** from a separate compose file that builds from this repo, rebuild and
redeploy after a change with `docker compose up -d --build` in that deployment's folder. Don't
also run this repo's compose file on the same host, or the two containers clash.

For local development:

    docker compose up --build