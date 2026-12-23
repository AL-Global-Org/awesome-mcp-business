# Awesome MCP for Business [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of Model Context Protocol (MCP) servers that connect AI assistants to the business software companies already use: CRM, accounting, support, project management, documents, communication, e-commerce, marketing, HR and databases.

MCP is an open standard that lets an AI assistant read from and act in other software. This list is for operators and non-developers who want to connect assistants such as Claude or ChatGPT to the systems their team already runs on, not for developer tooling. It prefers servers published by the vendor itself (🏢) and includes community servers only where no vendor server was found and the repository shows recent activity.

**Maintained by [LaunchApp](https://github.com/launchapp-dev).** Contributions welcome — see [contributing.md](contributing.md).

---

## Contents

- [CRM & Sales](#crm--sales)
- [Accounting & Finance](#accounting--finance)
- [Helpdesk & Support](#helpdesk--support)
- [Project & Work Management](#project--work-management)
- [Documents & Storage](#documents--storage)
- [Communication & Email](#communication--email)
- [E-commerce](#e-commerce)
- [Marketing & Analytics](#marketing--analytics)
- [HR & Recruiting](#hr--recruiting)
- [Databases & Spreadsheets](#databases--spreadsheets)
- [Automation & Catalogs](#automation--catalogs)
- [Using MCP Servers](#using-mcp-servers)
- [Official Spec & Registry](#official-spec--registry)
- [Security](#security)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

---

## Legend

- 🏢 Official (published by the vendor)
- 🟢 Open source
- ☁️ Hosted remote server
- 🏠 Runs locally
- ⭐ Editor's pick

Badges describe what the linked page or repository states. Availability, plans and beta status change often, so check the vendor page before relying on an entry. Each entry's checks are recorded in [SOURCES.md](SOURCES.md).

---

## CRM & Sales

Connect an assistant to contacts, companies, deals and pipelines.

- [Attio](https://docs.attio.com/mcp/overview) 🏢 ☁️ — Hosted MCP server that gives AI tools access to an Attio workspace; sign-in is through your Attio account with OAuth, with no API keys.
- [Dynamics 365 Sales MCP Server](https://learn.microsoft.com/en-us/connectors/d365salesmcpserver) 🏢 ☁️ — Microsoft Learn reference for the Dynamics 365 Sales MCP server, which lets users interact with Dynamics 365 Sales MCP tools.
- [HubSpot MCP server](https://developers.hubspot.com/ai-tools/mcp) 🏢 ☁️ ⭐ — HubSpot's MCP server for connecting AI tools to CRM data; the page lists tools such as search_crm_objects, get_crm_objects and manage_crm_objects.
- [LinkedCamp MCP server](https://docs.linkedcamp.com/mcp/overview) 🏢 ☁️ — Hosted remote MCP server that lets AI assistants such as Claude, ChatGPT and Cursor run LinkedIn and email outreach: build campaigns and sequences, manage leads, triage the unified inbox and pull reports; requires a LinkedCamp Pro or Agency plan.
- [Pipedrive MCP](https://www.pipedrive.com/en/features/mcp-server) 🏢 ☁️ — Pipedrive's native MCP server that gives an AI assistant access to live CRM data, for use with Claude, ChatGPT and other MCP-compatible tools.
- [Salesforce Hosted MCP Servers](https://github.com/forcedotcom/mcp-hosted) 🏢 🟢 ☁️ — Salesforce-hosted MCP servers that let AI assistants such as Claude and ChatGPT connect to Salesforce logic and assets with authentication and governance.
- [Zoho CRM MCP servers](https://www.zoho.com/crm/developer/docs/mcp/overview.html) 🏢 ☁️ — Zoho's MCP servers that provide CRM operations as tools for an AI agent, including a system-provided server with the full CRM tool set.
- [Zoho MCP](https://www.zoho.com/mcp/) 🏢 ☁️ — Zoho's product for connecting LLMs such as GPT or Claude to Zoho's APIs, data models and actions.

## Accounting & Finance

Bookkeeping, payments, spend management and invoicing.

- [All AI Data API](https://allai-api.allaihq.workers.dev) 🏢 ☁️ — All AI LLC's hosted remote MCP server and API lets AI assistants generate invoice and quote PDFs, fill templates, create SEPA and NACHA payment files, validate IBANs and VAT numbers, and run business calculators; 3 free trial calls a day, then prepaid credits or x402 USDC on Base.
- [Brex MCP](https://developer.brex.com/docs/mcp) 🏢 ☁️ — Brex's MCP server lets AI assistants work with a Brex account: expenses, users, cards, banking transactions and bills, with each user connecting through their own credentials.
- [PayPal MCP server](https://developer.paypal.com/ai-tools/mcp-server) 🏢 ☁️ 🏠 — PayPal's MCP server for merchants, available to run locally or as a remote server that keeps a single login across devices.
- [QuickBooks Online MCP Server](https://github.com/intuit/quickbooks-online-mcp-server) 🏢 🟢 🏠 — Intuit's server that exposes QuickBooks Online features as MCP tools; it requires registering an app in the Intuit Developer Portal.
- [Ramp MCP](https://agents.ramp.com/docs/guides/connecting) 🏢 ☁️ — Ramp's documentation for connecting AI clients, including custom MCP clients, to a Ramp account through Ramp MCP.
- [RechnungCheck MCP server](https://github.com/wenboteng/xrechnung-validator) 🏢 ☁️ — RechnungCheck's hosted remote server lets AI assistants validate German XRechnung (UBL/CII) and ZUGFeRD e-invoices with the official KoSIT rules and extract the XML from ZUGFeRD PDFs, usable without an API key.
- [SepaCheck MCP server](https://github.com/wenboteng/sepa-validator) 🏢 ☁️ — SepaCheck's hosted remote server lets AI assistants validate SEPA pain.001 and pain.008 payment files and camt.053/054 statements and convert camt statements to JSON or CSV, usable without an API key.
- [Sipiteno agent pre-checks MCP](https://sipiteno.com/connect) 🏢 ☁️ — Sipiteno's hosted remote MCP server lets AI assistants run business pre-checks before acting, including EU VAT number validation (VIES) at $0.01, IBAN validation at $0.005 and OFAC sanctions screening at $0.005, paid per call via x402 with no account or API key.
- [Square MCP server](https://developer.squareup.com/docs/mcp) 🏢 ☁️ 🏠 — Square's MCP server, currently in beta, which can be used as a remote server hosted by Block or run locally.
- [Stripe MCP server](https://docs.stripe.com/mcp) 🏢 ☁️ — Stripe's MCP server provides tools AI agents can use to interact with the Stripe API and search Stripe's knowledge base, including documentation and support articles.
- [Xero MCP Server](https://github.com/XeroAPI/xero-mcp-server) 🏢 🟢 🏠 — Xero's server bridging the MCP protocol and Xero's API, covering contacts, the chart of accounts and invoices, with OAuth2 custom connections.
- [XRechnung Pro MCP server](https://xrechnung-pro.de/ki-agenten) 🏢 ☁️ — XRechnung Pro's remote server lets AI assistants create and validate German e-invoices (XRechnung and ZUGFeRD), usable without an API key for three invoices per month.

## Helpdesk & Support

Tickets, conversations and customer support data.

- [Dynamics 365 Customer Service MCP Server](https://learn.microsoft.com/en-us/connectors/d365customerservicemcpserver/) 🏢 ☁️ — Microsoft Learn reference for the Dynamics 365 customer service MCP server and its tools.
- [Freshdesk MCP (effytech)](https://github.com/effytech/freshdesk_mcp) 🟢 🏠 — Community server for Freshdesk that lets AI models work with Freshdesk modules and perform support operations; no Freshworks-published server was found.
- [Front MCP server](https://help.front.com/en/articles/4883136) 🏢 ☁️ — Front's MCP server lets external AI tools such as Claude and ChatGPT connect to Front, respecting each user's permissions in Front.
- [Gorgias MCP](https://docs.gorgias.com/en-US/connect-your-ai-assistant-to-gorgias-6310546) 🏢 ☁️ — Gorgias' MCP lets an AI assistant such as Claude or ChatGPT read and analyze tickets and manage a helpdesk through conversation.
- [Help Scout MCP](https://docs.helpscout.com/article/1779-connect-your-ai-agent-with-help-scout-to-search-conversations-and-pull-reports) 🏢 ☁️ — Help Scout's read-only connector for searching conversations and pulling customer, mailbox and Docs data from Claude, ChatGPT, Cursor and other tools; available on Standard, Plus and Pro plans.
- [Intercom MCP](https://developers.intercom.com/docs/guides/mcp) 🏢 ☁️ — Remote MCP server hosted by Intercom for US and EU hosted workspaces; AU hosted workspaces are not yet supported.
- [Zendesk MCP Server (reminia)](https://github.com/reminia/zendesk-mcp-server) 🟢 🏠 — Community MCP server for Zendesk; no vendor-published general-purpose server was verified.

## Project & Work Management

Tasks, projects, boards, wikis and issue tracking.

- [Asana MCP server](https://developers.asana.com/docs/using-asanas-mcp-server) 🏢 ☁️ — Asana's MCP server lets AI assistants and other applications access the Asana Work Graph.
- [Atlassian MCP Server](https://github.com/atlassian/atlassian-mcp-server) 🏢 🟢 ☁️ ⭐ — Atlassian's official remote MCP server for Jira, Confluence, Jira Service Management, Bitbucket and Compass.
- [ClickUp MCP](https://clickup.com/integrations/mcp) 🏢 ☁️ — ClickUp's MCP server signs in through ClickUp OAuth and works with Claude, ChatGPT, Cursor, Copilot Studio and other MCP clients; calls are rate limited per person over a rolling 24 hours.
- [Linear MCP server](https://linear.app/docs/mcp) 🏢 ☁️ — Centrally hosted Linear server with tools for finding, creating and updating issues, projects and comments.
- [monday.com MCP](https://github.com/mondaycom/mcp) 🏢 🟢 ☁️ — monday.com's MCP and agent toolkit, with a hosted MCP option recommended in the README.
- [Notion MCP](https://developers.notion.com/guides/mcp/overview) 🏢 ☁️ — Notion's MCP lets an AI assistant search a workspace, create and edit pages, and manage databases.
- [Trello MCP Server](https://github.com/atlassian/trello-mcp-server) 🏢 🟢 ☁️ — Atlassian's official cloud-hosted MCP server for Trello boards, lists, cards and checklists.

## Documents & Storage

Files, folders and agreements. Google Drive and SharePoint content is reachable through the Google Workspace and Work IQ entries under Communication.

- [ALL AI FORMS](https://allaiforms.com/developers/) 🏢 ☁️ — ALL AI FORMS's hosted remote MCP server and free read-only catalog API let AI assistants search 7,727 blank U.S. government and court forms, contract templates and guides, with official source links.
- [Box MCP server](https://developer.box.com/guides/box-mcp) 🏢 ☁️ — Box's hosted MCP endpoint, through which agents call Box tools such as search, Box AI and folders; you connect to it rather than running the server yourself.
- [Docusign MCP Server](https://www.docusign.com/blog/docusign-mcp-server-general-availability) 🏢 ☁️ — Docusign's announcement that its MCP server is generally available, for sending, tracking, searching and analyzing agreements from AI agents.
- [Dropbox remote MCP server](https://help.dropbox.com/integrations/connect-dropbox-mcp-server) 🏢 ☁️ — Dropbox's remote MCP server, in beta, for accessing files, folders and supported Dropbox Paper docs from clients such as Cursor, Claude or ChatGPT.

## Communication & Email

Chat, email, calendars and meetings.

- [Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers) 🏢 ☁️ ⭐ — Google's remote MCP servers, one per product, covering Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat, Tasks and the People API, inheriting the user's own permissions.
- [Slack MCP server](https://docs.slack.dev/ai/slack-mcp-server/) 🏢 ☁️ — Slack's MCP server provides tools for searching, retrieving and sending messages, canvases, users, files, lists and to-dos; admins can approve and manage MCP client integrations.
- [Work IQ MCP](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/work-iq/mcp/overview) 🏢 ☁️ — Microsoft's MCP server for Microsoft 365 operations on mail, calendar, files, chats and more, authenticating with Microsoft Entra ID.
- [Zoom MCP Server](https://developers.zoom.us/docs/mcp/zoom-mcp-server/) 🏢 ☁️ — Serverless Zoom-hosted MCP server, over streamable HTTP, that connects Zoom Workplace to AI tools.

## E-commerce

Stores, catalogs, orders and customers.

- [BigCommerce MCP](https://docs.bigcommerce.com/developer/api-reference/mcp/overview) 🏢 ☁️ — BigCommerce documents three MCP options: Storefront MCP for shopping agents, WebMCP for browser assistants, and Store Management MCP for administrators handling products, prices, inventory, promotions and refunds.
- [Shopify AI Toolkit](https://github.com/Shopify/Shopify-AI-Toolkit) 🏢 🟢 — Shopify's agent plugin giving AI tools access to Shopify documentation, API schemas and code validation, plus store management through the CLI.
- [WooCommerce MCP integration](https://developer.woocommerce.com/docs/features/mcp/) 🏢 🟢 — WooCommerce registers product and order abilities in WordPress so AI clients can use them through the MCP Adapter plugin; the feature is in developer preview.

## Marketing & Analytics

Campaigns, email, advertising, SEO and product analytics.

- [Ace Data Cloud Maestro MCP](https://github.com/AceDataCloud/MaestroMCP) 🏢 🟢 ☁️ 🏠 — Produce a campaign video from a brief and product references, then use the original task ID to revise the narration or extend the cut with paid API access.
- [Adspy MCP server](https://www.adspy.sh/connect) 🏢 ☁️ — Adspy's hosted MCP server for searching brands' public Meta and Google ads and their organic TikTok, YouTube and Instagram posts from AI assistants, with OAuth or API-key sign-in; requires a paid plan (from $19 a month) after a 3-day free trial that needs a card.
- [Ahrefs MCP](https://help.ahrefs.com/en/articles/13913559-getting-started-with-ahrefs-mcp) 🏢 ☁️ — Hosted Ahrefs MCP server connecting Ahrefs data to tools such as ChatGPT, Claude and Copilot, available on Lite and higher plans.
- [Amplitude MCP Server](https://amplitude.com/docs/amplitude-ai/amplitude-mcp) 🏢 ☁️ — Amplitude's OAuth-based MCP server that reads and writes charts, dashboards, experiments, cohorts, events and properties from natural-language prompts.
- [ASOAPI MCP server](https://asoapi.dev/mcp) 🏢 ☁️ — ASOAPI's hosted Streamable HTTP MCP server for querying App Store and Google Play charts, app reviews, breakout apps, and keyword metrics across 8+ markets, with a free preview tier (5 calls/hour) and optional API key.
- [B2B Influencers MCP server](https://b2binfluencer.marketing/for-agents/) 🏢 ☁️ — Search B2B creators, newsletters and podcasts by topic and check past sponsors through a free, read-only server with no API key.
- [FairValid MCP server](https://fairvalid.com/help/mcp) 🏢 ☁️ — Hosted MCP server for verifying supplied email addresses and retrieving job results from a FairValid account, with OAuth or API-key authentication and 300 monthly free credits shared with FairMatch before paid additional use.
- [Fenn.sh MCP server](https://fenn.sh/mcp) 🏢 ☁️ — Fenn.sh's hosted MCP server for pulling a site's AI-search audit issues, suggested fixes and ready-to-paste fix prompts into Claude, ChatGPT or other MCP clients with a Bearer API key; tools that would change a site only queue the request for a person to approve, and it requires a paid Fenn.sh plan (from $29 a month).
- [Google Ads MCP server](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) 🏢 🏠 — Google's developer guide for configuring and running the Google Ads MCP server locally.
- [Google Analytics MCP server](https://github.com/googleanalytics/google-analytics-mcp) 🏢 🟢 — Google's MCP server that lets AI assistants query Google Analytics reports, realtime data and account and property information.
- [Improvado MCP server](https://improvado.io/docs-section-topic/improvado-mcp) 🏢 ☁️ - Hosted OAuth MCP server for querying connected advertising, analytics, and CRM data from an Improvado workspace.
- [Klaviyo MCP server](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server) 🏢 ☁️ — Klaviyo's MCP server connects AI clients to Klaviyo data through its APIs.
- [Maestro B2B Ad Library MCP server](https://maestrogtm.com/b2b-ad-library/connect/) 🏢 ☁️ — Hosted server for searching LinkedIn and Meta ads without an account or API key, with a personal key required to save ads to boards.
- [Magic Hour MCP server](https://magichour.ai/mcp) 🏢 🟢 ☁️ — Magic Hour's hosted MCP server for generating and editing AI videos, images, lip sync, and audio assets for marketing campaigns from AI assistants, with OAuth 2.1 or API-key sign-in and a free tier (300 signup credits plus up to 7 daily 100-credit claims, no card required) before paid plans.
- [Mailchimp MCP server](https://mailchimp.com/integrations/mailchimp-mcp/) 🏢 ☁️ — Mailchimp's MCP server for asking about campaign and audience performance, segmenting contacts and drafting campaigns; features vary by plan.
- [MartLLM MCP server](https://martllm.com/docs/mcp) 🏢 ☁️ — MartLLM's hosted server to list media models with prices and generate image, video, music and speech, quoted before it spends; generation requires prepaid credit, with no free tier.
- [Meta Ads MCP server](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview) 🏢 — Overview of Meta's Ads MCP server in Meta for Developers' ads AI connectors documentation.
- [Mixpanel MCP Server](https://docs.mixpanel.com/docs/mcp) 🏢 ☁️ — Mixpanel's MCP server uses each user's own Mixpanel credentials, so existing project permissions apply; organization admins can disable it.
- [PostHog MCP server](https://posthog.com/docs/model-context-protocol) 🏢 ☁️ — PostHog's MCP server, with tools for dashboards, notebooks, cohorts, alerts and more; some AI-powered tools are billed as PostHog AI spend.
- [Robot Speed MCP server](https://www.robot-speed.com/mcp) 🏢 🟢 ☁️ — Robot Speed's hosted MCP server for SEO audits, page speed, meta tags, broken links, schema and AI visibility checks, with a free endpoint that needs no account and is rate-limited and read-only.
- [SeedTopic MCP Server](https://seedtopic.com/api-docs?lang=en#mcp) 🏢 🟢 🏠 — Official zero-dependency Python 3.10+ stdio MCP server for subreddit rule pre-checks, 3-tier deletion-risk advisories, and compliant Reddit publishing; includes an offline zero-key `--demo` mode (read-only) before optional pay-as-you-go publishing.
- [Semrush MCP](https://developer.semrush.com/api/basics/semrush-mcp/) 🏢 ☁️ — Semrush's MCP for pulling Semrush data through AI agents, for example to find competitor domains.

## HR & Recruiting

People data, payroll and applicant tracking.

- [Ashby MCP server](https://docs.ashbyhq.com/ashby-mcp-server-beta) 🏢 ☁️ — Ashby's beta MCP server for querying the recruiting pipeline, preparing for interviews and taking actions in Ashby; an Organization Admin must enable it.
- [BambooHR MCP server](https://documentation.bamboohr.com/docs/mcp-server) 🏢 ☁️ — BambooHR's MCP server connects a BambooHR account to AI assistants through an MCP client that can complete an OAuth authorization code flow.
- [Deel MCP server](https://developer.deel.com/mcp) 🏢 ☁️ — Deel's MCP server exposes Deel platform operations as tools that AI agents and assistants can invoke for the authenticated user.
- [Greenhouse MCP](https://support.greenhouse.io/hc/en-us/articles/53944054829083-Greenhouse-MCP-security-FAQ) 🏢 ☁️ — Greenhouse's FAQ with technical and security information about its MCP server, including how AI tools authenticate.
- [Gusto MCP server](https://docs.gusto.com/app-integrations/docs/mcp) 🏢 ☁️ — Gusto's official MCP server for connecting your own Gusto account; the docs advise using it in an isolated client session without other MCP servers.
- [Workable MCP server](https://workable.readme.io/reference/workable-mcp-server) 🏢 ☁️ — Workable's MCP server reference, including its OAuth discovery endpoints at mcp.workable.com.

## Databases & Spreadsheets

Structured data, bases, warehouses and sheets. Google Sheets access is part of the Google Workspace entry under Communication.

- [Airtable MCP server](https://support.airtable.com/articles/9897799762) 🏢 ☁️ — Airtable's MCP server for reading and updating records you have permission to access, from Claude, ChatGPT and other MCP-compatible tools.
- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) 🏢 🟢 — Google's open-source MCP server for databases, with prebuilt tools and a framework for custom ones.
- [MongoDB MCP Server](https://github.com/mongodb-js/mongodb-mcp-server) 🏢 🟢 🏠 — MongoDB's server for connecting AI tools to MongoDB databases and Atlas clusters.
- [Snowflake-managed MCP server](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp) 🏢 ☁️ — Snowflake-hosted MCP server that can serve Cortex Analyst, Cortex Search and Cortex Agents as tools, plus custom tools and SQL execution.
- [Supabase MCP](https://github.com/supabase/mcp) 🏢 🟢 — Supabase's server for connecting AI assistants to Supabase projects; the README recommends reading its security best practices first.

## Automation & Catalogs

Connectors that reach many apps, and catalogs of vendor-published servers.

- [Microsoft MCP catalog](https://github.com/microsoft/mcp) 🏢 🟢 — Catalog of official Microsoft MCP server implementations.
- [Zapier MCP](https://github.com/zapier/mcp) 🏢 🟢 ☁️ — Plugin distribution for the hosted Zapier MCP server, to connect an AI client to many apps.

## Using MCP Servers

Clients that let non-developers add MCP servers, and a plain-language introduction.

- [Claude custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) 🏢 — Anthropic's guide to adding remote MCP servers as custom connectors in Claude, Cowork and Claude Desktop; Free users are limited to one custom connector.
- [ChatGPT custom MCP servers](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) 🏢 — OpenAI's help article on connecting and testing custom MCP servers in ChatGPT and managing workspace permissions.
- [Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp) 🏢 — Microsoft's guide to extending a Copilot Studio agent with MCP servers, which supply resources, tools and prompts.
- [What is an MCP server?](https://launchapp.dev/guides/what-is-an-mcp-server) — Launchapp's plain-language explainer of what an MCP server is, how hosts, clients and servers fit together, with examples.
- [MCP server development cost](https://launchapp.dev/guides/mcp-server-development-cost) — Launchapp's guide to what an MCP server costs to build and run, covering cost drivers and published figures.

## Official Spec & Registry

The protocol itself and where servers are listed.

- [Model Context Protocol](https://modelcontextprotocol.io) 🏢 — Home of the open standard for connecting AI applications to external systems.
- [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28) 🏢 — The protocol specification, version 2026-07-28.
- [MCP specification repository](https://github.com/modelcontextprotocol/modelcontextprotocol) 🏢 🟢 — Source of the specification and documentation.
- [Official MCP Registry](https://registry.modelcontextprotocol.io) 🏢 ☁️ — The official registry of MCP servers.
- [MCP registry repository](https://github.com/modelcontextprotocol/registry) 🏢 🟢 — Open-source registry service for MCP servers.
- [MCP reference servers](https://github.com/modelcontextprotocol/servers) 🏢 🟢 — Reference server implementations maintained in the MCP project.

## Security

Risks and controls before you connect business data to an assistant.

- [MCP security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) 🏢 — The MCP project's security best-practices guidance for implementers.
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) — OWASP project listing the top security risks for MCP.
- [MCP server and AI agent security guide](https://launchapp.dev/guides/mcp-server-and-ai-agent-security) — Launchapp's guide to how MCP servers and agents are attacked and what stops it: prompt injection, tool permissions and the OWASP MCP and LLM Top 10.

---

## Related Lists

- [launchapp-dev/awesome-ai-search-visibility](https://github.com/launchapp-dev/awesome-ai-search-visibility) — Tools, standards and research for getting found and cited by AI assistants.
- [launchapp-dev/awesome-ai-adoption](https://github.com/launchapp-dev/awesome-ai-adoption) — Readiness frameworks, policies, governance and research for businesses starting with AI.
- [launchapp-dev/awesome-ai-team-training](https://github.com/launchapp-dev/awesome-ai-team-training) — Courses, prompt guides and AI literacy material for training non-engineering staff.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — The largest general list of MCP servers, across all categories.
- [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers) — Another curated list of MCP servers.
- [appcypher/awesome-mcp-servers](https://github.com/appcypher/awesome-mcp-servers) — Curated MCP servers grouped by category.
- [launchapp-dev/awesome-ai-coding-tools](https://github.com/launchapp-dev/awesome-ai-coding-tools) — AI tools for developers, including coding-focused MCP servers.

---

## Contributing

Know a vendor-published MCP server we missed? Open a PR. See [contributing.md](contributing.md) for inclusion criteria — we prioritize official servers for business software that are documented and actively maintained.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [LaunchApp](https://github.com/launchapp-dev) has waived all copyright and related or neighboring rights to this work.


---

Built and maintained by [Launchapp](https://launchapp.dev), a founder-led AI and software engineering company. We train AI, build with AI, and train teams to use it. Need [an MCP server for your own systems](https://launchapp.dev/services/mcp-server-development)? [Talk to the founders](https://launchapp.dev/contact).
