# MCP Print skills

The layout skills that MCP Print gives its assistant (magazine page, recipe card…). Every installed MCP Print reads
`index.json` here about every 15 minutes, checks its signature (`index.json.sig`, Ed25519) with the public key it
was installed with, then downloads the files it lists from `blobs/` and checks each one against its SHA-256.
A list or a file changed by anyone else is refused, and MCP Print keeps the skills it had.

`skills/<name>/SKILL.md` are the same files, to read. Do not edit this repository by hand: skills are published
with `npm run publish-skills` from MCP Print's folder.

Public key fingerprint (SHA-256 of the key, first 16 characters): `304aa245daf5ee6f`
