# Lab Trends

See how your lab results change over time. Compare a result with the lab’s reference range or chart it alongside medications and illnesses.

[Try the read-only demo](https://labs-demo.alexmiller.net) with fictional records.

![Latest results with watched tests and outliers shown against each lab’s reference range](docs/images/latest-results.png)

## Try it with an agent

```text
Read AGENTS.md in https://github.com/alexlmiller/lab-trends first.
Run the local demo and show me the spike in Morgan’s CRP history.
Use fictional records only, leave Workers AI off and tell me how to stop the server.
```

## Deploy your own

You need a Cloudflare account with R2 enabled. Check [costs and setup](docs/deploying.md) first.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/alexlmiller/lab-trends)

Choose a private repository and turn on **Protect with Cloudflare Access** for **All traffic** with the **Cloudflare account** policy. Sign in immediately after deployment. **The first person to sign in becomes the owner.**

[Import results](docs/importing.md) from a spreadsheet, PDF or photo. Review the extracted values before saving. Lab Trends doesn’t give medical advice.

## Updating

The deploy button creates an independent copy. [Pull updates](docs/deploying.md#updating) into your copy when ready. Pushing redeploys it.

## Privacy and security

Cloudflare stores records in your D1 database and uploads in your private R2 bucket. Enable two-factor authentication. Everyone you grant access can see and edit every person’s results.

Before importing, [check what’s shared](docs/how-it-works.md#privacy). Workers AI or your configured model provider receives partially redacted PDF text and unredacted photos. An AI Gateway may log those inputs. If you [connect an assistant](docs/mcp.md), its provider receives everything it reads.

[Backups and settings](docs/operating.md) · [Report a security issue](SECURITY.md) · [Contribute](CONTRIBUTING.md) · [MIT](LICENSE) · [Notices](NOTICE)
