# Local Google Analytics MCP launcher

Run Google's [Analytics MCP server](https://github.com/googleanalytics/google-analytics-mcp) locally over stdio with a read-only GA4 service account. This repository contains a launcher and example settings, not Google's server, credentials, or Analytics data. It does not open a listening port or enable upstream write tools.

## Set up

Use Python 3.10 or newer on macOS or Linux. Create a Google Cloud project with the Google Analytics Admin and Data APIs enabled. Give a dedicated service account **Viewer** access to only the GA4 properties you need. Store its JSON credential outside this checkout. Restrict the file to its owner with `chmod 600 /path/to/service-account.json`.

From the repository root:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install 'analytics-mcp==1.1.1'
cp config.env.example config.env
```

In `config.env`, set `GA_MCP_PROJECT_ID` to your project ID and `GA_MCP_CREDENTIALS` to the credential's absolute path. Keep `config.env` and the credential out of Git. Do not use a service account with write permissions.

In your MCP client, add a local server with stdio transport. Set the command to the absolute path of `ga-mcp-local` in this checkout, with no arguments. The client launches the server when needed. Its first authenticated test can be a read-only report for a known GA4 property.

## Test without credentials

Add `--tools-only` to the client entry, connect, and call `tools/list`. This checks startup and tool discovery only: Google authentication is deliberately unavailable in this mode. Remove the argument to run authenticated reports.

The upstream Analytics MCP package is maintained and licensed separately by Google.
