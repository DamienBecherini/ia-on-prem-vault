# Source tiers (domain classification)

Agent maintenance file — not reader-facing content.

Consumed by `npm run audit:sources` (`scripts/audit-sources.mjs`) to classify every cited external URL by evidence tier. Tiers follow `.agents/skills/vault-verify-content/references/source-verification.md`:

- **Tier A** — official documentation, vendor specs, standards bodies, peer-reviewed or widely cited papers, project docs. Strong support for factual and numeric claims.
- **Tier B** — reputable engineering blogs and benchmark publishers with disclosed hardware/model/quantization/runtime context. Usable with context.
- **Tier C** — SEO articles, consultancies' marketing blogs, forums, social media, unsourced benchmark tables. Anecdotal only; must not be the sole support for a numeric claim.

One domain per line. A domain matches itself and all its subdomains (`nvidia.com` covers `docs.nvidia.com`). `www.` is ignored. Hosts not listed are reported as **unclassified** by the audit so an agent can classify them here.

**Lifecycle:** `vault-verify-content` / `vault-refresh-outdated-content` add new hosts after judging them. `vault-maintenance-report` flags unclassified hosts. Keep the lists alphabetical.

---

## Tier A

- about.fb.com
- aclanthology.org
- acm.org
- ai.meta.com
- aider.chat
- aleph-alpha.com
- amd.com
- anssi.gouv.fr
- anthropic.com
- anythingllm.com
- apple.com
- arxiv.org
- avocatparis.org
- aws.amazon.com
- blog.google
- cisa.gov
- claude.com
- cloud-temple.com
- cloudflare.com
- cnil.fr
- congress.gov
- courtlistener.com
- crfm.stanford.edu
- cursor.com
- cveawg.mitre.org
- cyber.gouv.fr
- deepseek.com
- developers.googleblog.com
- docs.anythingllm.com
- docs.arize.com
- docs.aws.amazon.com
- docs.litellm.ai
- docs.openwebui.com
- docs.ray.io
- docs.searxng.org
- docs.sglang.ai
- docs.vllm.ai
- docs.docker.com
- ec.europa.eu
- eur-lex.europa.eu
- europa.eu
- esante.gouv.fr
- exolabs.net
- firecracker-microvm.github.io
- frame.work
- genai.owasp.org
- github.com
- githubusercontent.com
- govinfo.gov
- grafana.com
- groq.com
- hai.stanford.edu
- huggingface.co
- ico.org.uk
- ieee.org
- infinibandta.org
- infomaniak.com
- intel.com
- ionos.com
- jan.ai
- jedec.org
- justice.gov
- khoj.dev
- kubernetes.io
- kb.cert.org
- langchain-ai.github.io
- langfuse.com
- learn.microsoft.com
- legifrance.gouv.fr
- llama.com
- lmstudio.ai
- lmsys.org
- microsoft.com
- milvus.io
- mistral.ai
- mlcommons.org
- modelcontextprotocol.io
- nature.com
- nber.org
- near.ai
- neo4j.com
- nist.gov
- nvidia.com
- nvidia.github.io
- ollama.com
- openai.com
- openhands.dev
- ovhcloud.com
- owasp.org
- pcisig.com
- pclob.gov
- phala.com
- prem.io
- privatemode.ai
- prometheus.io
- pypi.org
- qdrant.tech
- qwen.ai
- qwenlm.github.io
- research.meta.ai
- senat.fr
- support.google.com
- swebench.com
- tailscale.com
- tenstorrent.com
- thunderbolttechnology.net
- tinfoil.sh
- tinyhumans.ai
- twingate.com
- vllm.ai
- xca-attacks.github.io
- z.ai

## Tier B

- akingump.com
- anandtech.com
- anyscale.com
- arena.ai
- artificialanalysis.ai
- baseten.co
- bleepingcomputer.com
- blog.vllm.ai
- blogs.vmware.com
- chipsandcheese.com
- crunchydata.com
- damien.becherini.fr
- developer.apple.com
- economist.co.kr
- fireworks.ai
- hardwareluxx.de
- latent.space
- lmarena.ai
- martinfowler.com
- modal.com
- nesta.org.uk
- notebookcheck.net
- opb.org
- phoronix.com
- semianalysis.com
- servethehome.com
- simonwillison.net
- spheron.network
- techcrunch.com
- techpowerup.com
- theregister.com
- tinyhumans.gitbook.io
- together.ai
- tomshardware.com
- trendforce.com
- tweaktown.com
- vals.ai
- vitallaw.com
- web.archive.org
- wiz.io
- xda-developers.com
- yahoo.com
- zed.dev

## Tier C

- ayinedjimi-consultants.fr
- craftrigs.com
- dev.to
- hashnode.dev
- linkedin.com
- llmhardware.io
- lyzr.ai
- medium.com
- particula.tech
- quora.com
- reddit.com
- sitepoint.com
- substack.com
- towardsdatascience.com
- twitter.com
- videocardz.com
- x.com
- xzh.me
- youtube.com
