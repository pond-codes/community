# Contributing

1. Put your skill, character, pipeline or plugin in a public git repository with a license.
2. Use **Share yours** in Pond, or open a pull request that adds `requests/<name>.json` in the format shown in the README.
3. We check what it can do (files, commands, network, other tools). Anything that hides what it does, asks for secrets
   in plain files, or downloads code at run time is not listed.
4. A plugin's `.mcp.json` names a remote `https` server or a command from its own repository, with keys as `${NAME}`
   placeholders. Say in `metadata.pond.connect` how sign-in works and whether it costs money (see the README).
5. Once merged, it appears in Community for everyone, with your name on it.

Be kind in issues and reviews. Reports go through the `report` label.
