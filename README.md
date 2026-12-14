# Robert Ressl

I’m an AI systems engineer in Zürich. I work on LLM inference and on controlling what AI agents can do. At home, I use Home Assistant to measure everything from [heat pump efficiency](https://github.com/ressl/esphome-wpf7-wilo-bt) to espresso extraction.

## Projects I maintain

- [LLM inference recipes](https://github.com/ressl/llm-inference-recipes) — With an FP4 cache, my six-GPU setup ran [two independent million-token contexts](https://github.com/ressl/llm-inference-recipes/blob/main/recipes/deepseek-v4.1-flash/6x-rtx-pro-6000-blackwell/benchmarks/fp4-cache.md). I publish the configurations, measurements and limits.
- [MCP Firewall](https://github.com/ressl/mcp-firewall) — Apply policies to agent tool calls and keep a record of each decision.
- [Paperless Archivist](https://github.com/ressl/paperless-archivist) — Extract metadata from scanned documents and review suggested changes in Paperless-ngx workflows.
- [Rspamd Mammoth](https://github.com/ressl/rspamd-mammoth) — Combine email authentication signals with model predictions to flag spam and phishing in Rspamd.
- [Ferriprint](https://github.com/ressl/ferriprint) — Let IPP clients print through existing CUPS queues and native drivers.
- [MARO Model 1](https://github.com/ressl/maro-model-1) — Control an espresso machine from Home Assistant and compare pressure and flow curves. It works with my [Mahlkönig grinder integration](https://github.com/ressl/mahlkoenig-e64-ws).

I also maintain [DS4246 Monitor](https://github.com/ressl/ds4246-monitor) for Linux disk enclosures and [XDR Display Duo](https://github.com/ressl/xdr-display-duo) for stereo audio across two displays on macOS.

Browse the project pages in [English](https://ressl.ch/projects/) or [German](https://ressl.ch/de/projects/). The [project index for AI agents](https://raw.githubusercontent.com/ressl/ressl/main/llms.txt) links to setup instructions, repository guides and test commands by project.

## Merged contributions

I added Echo Wall Clock support to [LibreEcho-UI](https://github.com/aslater3/LibreEcho-UI/pull/553) and enabled it on second-generation Echo devices in [techo5](https://github.com/HuskerMinion/techo5/pull/722).

I also contributed to Chef’s [Ohai](https://github.com/chef/ohai/pull/1303) and to cookbooks for [Tomcat](https://github.com/sous-chefs/tomcat/pull/327), [sudo](https://github.com/chef-boneyard/sudo/pull/85) and [MySQL](https://github.com/sous-chefs/mysql/pull/444).

## Experimental forks

I maintain an [experimental vLLM fork](https://github.com/ressl/vllm) for testing DSpark across pipeline stages. The experiment is separate from the FP4 measurements above.

[Website](https://ressl.ch/) · [Current projects](https://github.com/search?q=user%3Aressl+is%3Apublic+fork%3Afalse+archived%3Afalse+-repo%3Aressl%2Fressl+-repo%3Aressl%2F.github&type=repositories) · [Project archive](https://github.com/search?q=user%3Aressl+is%3Apublic+archived%3Atrue&type=repositories) · [Merged contributions to other projects](https://github.com/search?q=is%3Apr+author%3Aressl+is%3Amerged+is%3Apublic+-user%3Aressl&type=pullrequests)
