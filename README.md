# 🆓 Awesome Free Tier

> A comprehensive, curated list of free-tier services across infrastructure, development, design, AI, productivity, and everything in between.
> 
> **Legend:** 🟢 Always Free · 🟡 Free with limits (generous) · 🔵 Free trial / credits · ⭐ Best in category

---

## Table of Contents

- [☁️ Cloud & VPS](#️-cloud--vps)
- [🌐 Domains & DNS](#-domains--dns)
- [🔒 SSL & Security](#-ssl--security)
- [🚀 App Hosting & Deployment](#-app-hosting--deployment)
- [🗄️ Databases](#️-databases)
- [📦 Object Storage](#-object-storage)
- [⚡ CDN](#-cdn)
- [🔧 CI/CD](#-cicd)
- [🐳 Containers & Kubernetes](#-containers--kubernetes)
- [📡 Serverless & Edge](#-serverless--edge)
- [📊 Monitoring & Observability](#-monitoring--observability)
- [🔐 Auth & Identity](#-auth--identity)
- [📧 Email (Transactional & Forwarding)](#-email-transactional--forwarding)
- [💬 Messaging & Notifications](#-messaging--notifications)
- [🗺️ Maps & Geolocation](#️-maps--geolocation)
- [🔍 Search](#-search)
- [🌍 Translation & NLP APIs](#-translation--nlp-apis)
- [📁 Git Hosting](#-git-hosting)
- [🤖 AI & LLM Tools](#-ai--llm-tools)
- [💻 Code Editors & IDEs](#-code-editors--ides)
- [🧪 API Testing & Mocking](#-api-testing--mocking)
- [🖥️ Design — UI/UX](#️-design--uiux)
- [🎨 Graphic Design & Image Editing](#-graphic-design--image-editing)
- [🖼️ Icons, Illustrations & Assets](#️-icons-illustrations--assets)
- [📸 Stock Photos & Media](#-stock-photos--media)
- [🔤 Fonts](#-fonts)
- [🎬 Video & Animation](#-video--animation)
- [🎵 Music & Audio](#-music--audio)
- [📝 Productivity & Docs](#-productivity--docs)
- [📋 Project Management](#-project-management)
- [💌 Forms & Surveys](#-forms--surveys)
- [📈 Analytics](#-analytics)
- [🧰 Low-Code / No-Code](#-low-code--no-code)
- [🛒 E-commerce](#-e-commerce)
- [🔗 URL Shorteners & Link Tools](#-url-shorteners--link-tools)
- [🧑‍💻 Learning & Education](#-learning--education)
- [🔧 Self-Hosted Software](#-self-hosted-software)
- [🛡️ VPN & Tunneling](#️-vpn--tunneling)
- [🌐 Browser & Scraping Tools](#-browser--scraping-tools)
- [🪝 Webhooks & Automation](#-webhooks--automation)
- [🧭 Miscellaneous Dev Tools](#-miscellaneous-dev-tools)
- [📰 CMS & Blogging](#-cms--blogging)
- [🧪 Testing & QA](#-testing--qa)
- [🔑 Security & Privacy](#-security--privacy)
- [💬 Community & Forum Tools](#-community--forum-tools)
- [📡 API & Backend Services](#-api--backend-services)
- [🏠 Homelab & Self-Hosting Infrastructure](#-homelab--self-hosting-infrastructure)
- [🌐 Networking Tools](#-networking-tools)
- [📱 Mobile Development](#-mobile-development)
- [🎓 Developer Education & References](#-developer-education--references)
- [🖨️ Infrastructure as Code (IaC)](#️-infrastructure-as-code-iac)
- [🐧 Linux & Server Tools](#-linux--server-tools)
- [📲 Social & Communication](#-social--communication-privacy-first)
- [💰 Finance & Business](#-finance--business-free-tier)
- [🔬 AI/ML Development](#-aiml-development)

---

## ☁️ Cloud & VPS

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Oracle Cloud** 🟢 | 2x AMD micro VMs (1 GB RAM each), OR up to 4 ARM cores + 24 GB RAM (Ampere A1) | Best always-free compute; ARM architecture; account termination risk for idle accounts |
| **Google Cloud (GCP)** 🟢 | e2-micro instance in us-regions, 30 GB HDD | Stable, reliable; $300 credits for new users |
| **AWS Free Tier** 🟡 | t2.micro/t3.micro 750 hrs/month for 12 months | Time-limited; $200 credits; 30+ always-free services |
| **Azure** 🟡 | B1s VM for 12 months, 750 hrs/month | $200 credit + annual $100 for students |
| **Fly.io** 🟢 | 3x shared VMs, 3 GB storage, 160 GB bandwidth | Great for small apps; pay-as-you-go after limits |
| **Render** 🟢 | 1x free web service (750 hrs/month), 1 GB RAM | Spins down after 15 min inactivity |
| **Railway** 🟡 | $5 trial credit + $1/month ongoing | Best DX; credits burn fast on heavier apps |
| **Koyeb** 🟢 | 2 nano instances (512 MB RAM, 0.1 vCPU), scale-to-zero | Good for lightweight European-hosted services |
| **Cloudflare Workers** 🟢 | 100k requests/day, 128 MB memory | Edge compute; no cold starts |
| **Deta Space** 🟢 | Personal cloud OS; unlimited Micros | Unique personal cloud model |

---

## 🌐 Domains & DNS

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare DNS** 🟢 | Free DNS for unlimited domains | Fastest public DNS; acts as CDN too |
| **eu.org** 🟢 | Free subdomain (e.g., `yourname.eu.org`) | Legitimate, respected, manual approval |
| **is-a.dev** 🟢 | Free `.dev` subdomain via GitHub PR | Popular with developers |
| **Codeberg.page** 🟢 | `yourname.codeberg.page` | Free with Codeberg hosting |
| **Vercel / Netlify / CF Pages** 🟢 | `*.vercel.app`, `*.netlify.app`, `*.pages.dev` | Instant free subdomain with deployment |
| **FreeDNS (afraid.org)** 🟢 | Free subdomain from 100k+ shared domains | Old but reliable |
| **DuckDNS** 🟢 | Free dynamic DNS subdomains | Great for home servers / self-hosting |
| **No-IP** 🟡 | 3 free dynamic DNS hostnames | Requires monthly confirmation to keep free |
| **Desec.io** 🟢 | Free DNS hosting for your own domain | Privacy-focused, no tracking |

> ⚠️ **Reality check:** True free `.com`/`.net` domains don't exist permanently. Most "free" domain offers are first-year promotions bundled with hosting plans.

---

## 🔒 SSL & Security

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Let's Encrypt** 🟢 | Free SSL/TLS certificates, unlimited | The standard; auto-renews with Certbot |
| **ZeroSSL** 🟢 | 3 free 90-day certs/month | Alternative to Let's Encrypt |
| **Cloudflare SSL** 🟢 | Universal SSL included in free plan | Auto-provisioned, no setup needed |
| **Snyk** 🟡 | Free for open-source; limited private scans | Dependency vulnerability scanning |
| **OWASP ZAP** 🟢 | Fully free, open-source | Web app security scanner |
| **Trivy** 🟢 | Fully free, open-source | Container & filesystem vulnerability scanner |

---

## 🚀 App Hosting & Deployment

### Static Sites

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare Pages** 🟢 | 500 builds/month, unlimited sites, unlimited bandwidth | Best for static + full-stack via Workers |
| **Vercel** 🟢 | 100 GB bandwidth, unlimited deployments, preview URLs | Best for Next.js / React |
| **Netlify** 🟢 | 100 GB bandwidth, 300 build minutes, form handling | Best for JAMstack, deploy previews |
| **GitHub Pages** 🟢 | Free static hosting, 100 GB/month soft cap | Simple, Git-based; public repos only |
| **Surge.sh** 🟢 | Unlimited projects, custom domains | CLI-first, very simple |
| **Tiiny.host** 🟢 | Host a folder as a site in seconds | Good for quick demos |

### Full-Stack / Dynamic

| Service | Free Tier | Notes |
|---|---|---|
| **Render** 🟢 | 750 hrs/month web service, free PostgreSQL (30-day) | Full-stack; cold starts on free |
| **Railway** 🟡 | $5 + $1/month credits | Best DX; not truly always-free |
| **Fly.io** 🟢 | 3 shared VMs; 160 GB outbound | Docker-based; excellent CLI |
| **Deno Deploy** 🟢 | 100k requests/day, 100 GB bandwidth | Edge TypeScript runtime |
| **PythonAnywhere** 🟡 | 1 web app, limited CPU, MySQL | Good for Python/Django/Flask |

---

## 🗄️ Databases

### Relational (SQL)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Supabase** 🟢 | PostgreSQL + Auth + Storage + Realtime + Edge Functions | Best all-in-one; pauses after 1 week inactivity |
| **Neon** 🟢 | Serverless PostgreSQL, 0.5 GB storage, scale-to-zero | Best for serverless; branching feature |
| **PlanetScale** 🟡 | MySQL-compatible, 5 GB storage (verify current status) | Branching model; hobby tier changes often |
| **Turso** 🟢 | 500 DBs, 9 GB storage, 1 billion row reads/month | LibSQL / SQLite at the edge |
| **ElephantSQL** 🟢 | 20 MB shared PostgreSQL | Tiny Turtle plan; for small projects |
| **Aiven** 🔵 | $300 trial credits | Managed PostgreSQL, MySQL, Redis |

### NoSQL

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Firebase Firestore** 🟢 | 1 GB storage, 50k reads/day, 20k writes/day | Best for real-time apps; Google ecosystem |
| **MongoDB Atlas** 🟢 | 512 MB shared cluster (M0) | The standard free MongoDB; shared infra |
| **FaunaDB** 🟡 | 100k reads/day, 50k writes/day | Serverless; GraphQL native |
| **Upstash Redis** 🟢 | 10k requests/day, 256 MB | Redis at the edge; serverless model |
| **Redis Cloud** 🟢 | 30 MB free Redis instance | Official Redis offering |

### Other

| Service | Free Tier | Notes |
|---|---|---|
| **Cloudflare D1** 🟢 | 5 GB storage, 5M reads/day, 100k writes/day | SQLite at the edge via Workers |
| **Cloudflare KV** 🟢 | 100k reads/day, 1k writes/day, 1 GB stored | Key-value store |
| **Deta Base** 🟢 | Unlimited NoSQL | Part of Deta Space |

---

## 📦 Object Storage

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare R2** 🟢 | 10 GB/month, 1M Class A ops, 10M Class B ops | Zero egress fees — the killer feature |
| **Backblaze B2** 🟢 | 10 GB free storage | S3-compatible; cheap egress |
| **Storj** 🟢 | 25 GB storage, 25 GB bandwidth | Decentralized; S3-compatible |
| **Oracle Object Storage** 🟢 | 20 GB (part of Always Free) | Part of OCI free tier |
| **Wasabi** 🔵 | 30-day trial | S3-compatible; no egress fees on paid |

---

## ⚡ CDN

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare** 🟢 | Unmetered bandwidth, global PoPs, DDoS, WAF | Best free CDN, no bandwidth cap |
| **jsDelivr** 🟢 | Free CDN for npm/GitHub packages | For open-source libraries only |
| **Statically** 🟢 | Free CDN for GitHub/GitLab/Bitbucket assets | Static file CDN for open-source |
| **BunnyCDN** 🔵 | 14-day trial, 1 TB bandwidth | Fast; cheap paid plans |
| **AWS CloudFront** 🟡 | 1 TB/month + 10M requests free for 12 months | AWS ecosystem |
| **Firebase Hosting CDN** 🟢 | 10 GB storage, 360 MB/day transfer | Backed by Google's edge network |

---

## 🔧 CI/CD

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **GitHub Actions** 🟢 | 2,000 min/month (public repos: unlimited) | Industry standard; YAML workflows |
| **GitLab CI/CD** 🟢 | 400 min/month on free tier | Integrated with GitLab repos |
| **Woodpecker CI** 🟢 | Self-hosted, fully free | Lightweight; pairs with Gitea/Forgejo |
| **Drone CI** 🟢 | Self-hosted, open-source | Container-native; YAML pipelines |
| **CircleCI** 🟡 | 6,000 free credits/month | Linux + Docker; free for open source |
| **Travis CI** 🟡 | Limited free for open source | Declining but still exists |
| **Buildkite** 🟡 | Free for open-source projects | Fast; bring-your-own agents |

---

## 🐳 Containers & Kubernetes

| Service | Free Tier | Notes |
|---|---|---|
| **Docker Hub** 🟢 | Unlimited public image pulls | Rate limited for unauthenticated; 1 private repo |
| **GitHub Container Registry (GHCR)** 🟢 | Free for public repos | Best alternative to Docker Hub |
| **Fly.io** 🟢 | 3 shared VMs, runs Docker containers | Container-native deployment |
| **Oracle Container Registry** 🟢 | Part of OCI always-free | Free private container registry |
| **Civo** 🔵 | $250 credit (30 days) | Lightweight managed Kubernetes |
| **K3s** 🟢 | Fully free, self-hosted | Lightweight Kubernetes for small hardware |

---

## 📡 Serverless & Edge

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare Workers** 🟢 | 100k requests/day, 10ms CPU time | No cold starts; global edge |
| **Vercel Functions** 🟢 | 100k invocations/month, 5 min timeout | Tied to Vercel deployments |
| **Netlify Functions** 🟢 | 125k invocations/month | Tied to Netlify deployments |
| **AWS Lambda** 🟢 | 1M requests/month, 400k GB-sec compute | Always-free after 12-month trial |
| **Google Cloud Functions** 🟢 | 2M invocations/month | Always-free tier |
| **Deno Deploy** 🟢 | 100k requests/day | TypeScript-first edge runtime |
| **Supabase Edge Functions** 🟢 | 500k invocations/month | Deno-based; part of Supabase free |

---

## 📊 Monitoring & Observability

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Grafana + Prometheus** 🟢 | Fully open-source, self-hosted | The standard stack; unlimited |
| **Grafana Cloud** 🟢 | 50 GB logs, 10k series metrics, 50 GB traces | Managed version; generous free tier |
| **New Relic** 🟢 | 100 GB/month data ingest, 1 full-platform user | Usage-based; surprisingly generous |
| **Sentry** 🟢 | 5k errors/month, 10k performance units | Best error tracking; easy setup |
| **Datadog** 🟡 | Up to 5 hosts free | 1-day metric retention on free |
| **Uptime Robot** 🟢 | 50 monitors, 5-min intervals | Simple uptime monitoring |
| **Better Stack (Uptime)** 🟢 | 10 monitors, 3-min intervals | Modern; good UI |
| **Healthchecks.io** 🟢 | 20 checks, cron monitoring | Simple ping-based monitoring |
| **OpenTelemetry** 🟢 | Fully open-source | Vendor-neutral instrumentation standard |
| **Highlight.io** 🟢 | 500 sessions, 1k errors/month | Session replay + error tracking; open-source |

---

## 🔐 Auth & Identity

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Clerk** 🟢 | 10k MAU free | Best DX; pre-built UI components |
| **Auth0** 🟢 | 7,500 MAU free | Industry standard; powerful |
| **Firebase Auth** 🟢 | 50k MAU free | Most generous; Google ecosystem |
| **Supabase Auth** 🟢 | Unlimited users | Part of Supabase free tier |
| **Lucia** 🟢 | Open-source auth library | Self-hosted; no limits |
| **Keycloak** 🟢 | Self-hosted, fully free | Enterprise-grade SSO/IdP |
| **Ory** 🟢 | Open-source identity stack; cloud has free tier | Kratos (users) + Hydra (OAuth2) |
| **Hanko** 🟢 | 10k MAU; passkey-first | Modern passkey-based auth |
| **WorkOS** 🟡 | Free until $1M ARR (for startups) | Enterprise SSO, SCIM |

---

## 📧 Email (Transactional & Forwarding)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare Email Routing** 🟢 | Unlimited email forwarding to any inbox | Best free email forwarding for custom domains |
| **Resend** 🟢 | 3,000 emails/month, 100/day | Modern API; great DX |
| **Brevo (Sendinblue)** 🟢 | 300 emails/day, unlimited contacts | Good for newsletters + transactional |
| **Mailgun** 🟡 | 1,000 emails/month (Flex plan) | Powerful API |
| **SendGrid** 🟡 | 100 emails/day forever free | Twilio-owned; reliable |
| **ImprovMX** 🟢 | Free email aliases for 1 domain | Simple; great for custom domain email |
| **Forwardemail.net** 🟢 | Free email forwarding, open-source | Privacy-focused; you can self-host |
| **Zoho Mail** 🟢 | 5 users, 5 GB/user, 1 domain | Actual mailboxes, not just forwarding |
| **Mailchimp** 🟢 | 500 contacts, 1,000 sends/month | For newsletters |

---

## 💬 Messaging & Notifications

| Service | Free Tier | Notes |
|---|---|---|
| **Twilio** 🔵 | $15 trial credit | SMS/Voice/WhatsApp API |
| **Vonage (Nexmo)** 🔵 | $2 trial credit | SMS API |
| **Ntfy.sh** 🟢 | Free, open-source push notifications | Self-hostable; no apps needed |
| **OneSignal** 🟢 | Unlimited web push, 10k email/month | Push notifications for web/mobile |
| **Firebase Cloud Messaging** 🟢 | Unlimited push notifications | Mobile push via Google |
| **Svix** 🟢 | 50k messages/month | Webhooks as a service |
| **Knock** 🟡 | 10k monthly notifications free | Multi-channel notification routing |

---

## 🗺️ Maps & Geolocation

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Leaflet.js + OpenStreetMap** 🟢 | Fully free, open-source | No API key, no limits |
| **Mapbox** 🟡 | 50k map loads/month free | Beautiful maps; good free tier |
| **HERE Maps** 🟡 | 250k transactions/month free | Competitive with Google |
| **Maptiler** 🟡 | 100k tiles/month free | Open-source friendly |
| **IPinfo** 🟢 | 50k IP lookups/month | IP geolocation API |
| **ipapi.co** 🟢 | 30k requests/month | Simple IP geo lookup |

---

## 🔍 Search

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Meilisearch** 🟢 | Open-source, self-hosted, no limits | Fast; great DX; easy to run |
| **Algolia** 🟢 | 1M documents, 10k searches/month | Best hosted search; generous free |
| **Typesense** 🟢 | Open-source, self-hosted | Fast alternative to Algolia |
| **MeiliSearch Cloud** 🟡 | 100k documents, 10k searches | Managed version |
| **Elasticsearch** 🟢 | Open-source, self-hosted | The standard; resource-heavy |

---

## 🌍 Translation & NLP APIs

| Service | Free Tier | Notes |
|---|---|---|
| **DeepL API** 🟢 | 500k characters/month free | Best translation quality |
| **LibreTranslate** 🟢 | Self-hosted, fully free | Open-source; no limits when self-hosted |
| **Google Cloud Translation** 🟢 | 500k characters/month free | Part of GCP always-free |
| **Hugging Face Inference API** 🟢 | Free for public models | NLP, translation, classification, generation |
| **Perspective API** 🟢 | Free for toxicity detection | Google Jigsaw |

---

## 📁 Git Hosting

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Codeberg** 🟢 | Unlimited public/private repos, issues, CI via Woodpecker | Nonprofit; runs Forgejo; no bloat |
| **GitHub** 🟢 | Unlimited public repos, private repos with limits | Industry default; feature-rich |
| **GitLab.com** 🟢 | Unlimited private repos, 400 CI min/month | Full DevOps platform |
| **Sourcehut (sr.ht)** 🟡 | Paid after alpha; minimal, hacker-friendly | Email-based workflow; very minimal |
| **Gitea** 🟢 | Self-hosted, fully free | Lightweight; runs on Raspberry Pi |
| **Forgejo** 🟢 | Self-hosted, fully free | Gitea fork; community-governed |
| **Radicle** 🟢 | Decentralized, peer-to-peer git | No central server; offline-first |

---

## 🤖 AI & LLM Tools

### AI Assistants / Chatbots

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Claude (Anthropic)** 🟢 | Sonnet 4.6 access on free plan | Strong reasoning, long context, privacy-focused |
| **ChatGPT (OpenAI)** 🟢 | GPT-4o on free plan | Most popular; memory across sessions |
| **Google Gemini** 🟢 | Gemini 2.0 Flash; Google Workspace integration | Gmail/Docs/Drive integration free |
| **Perplexity AI** 🟢 | Web search + AI answers; daily limits | Best for research with citations |
| **HuggingChat** 🟢 | Open-source models via HF | No account needed; Llama, Mistral etc. |
| **Mistral AI** 🟢 | Le Chat free; API free tier | European; strong multilingual |

### AI Coding Assistants

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Codeium / Windsurf** 🟢 | Unlimited completions, free for individuals | Best free Copilot alternative |
| **GitHub Copilot** 🟡 | 2,000 completions/month + 50 chats | Free tier added late 2024 |
| **Continue (open-source)** 🟢 | Bring-your-own API key; VS Code/Neovim | Self-hosted AI coding; no lock-in |
| **Ollama** 🟢 | Run LLMs locally, fully free | Llama, Mistral, Phi locally; GPU recommended |
| **Tabnine** 🟢 | Basic completions free | Privacy-focused; local model option |

### AI Image Generation

| Service | Free Tier | Notes |
|---|---|---|
| **Leonardo AI** 🟢 | Daily token credits | Popular for game art / illustrations |
| **Adobe Firefly** 🟡 | 25 generative credits/month free | Commercially safe; Adobe integration |
| **Stable Diffusion (local)** 🟢 | Fully free, self-hosted | Requires GPU; unlimited generations |
| **ComfyUI / AUTOMATIC1111** 🟢 | Self-hosted Stable Diffusion UIs | Free; vast ecosystem |
| **Canva AI Image Gen** 🟡 | Limited free generations | Easy to use |

### AI Dev APIs

| Service | Free Tier | Notes |
|---|---|---|
| **Hugging Face Inference API** 🟢 | Free for public models | 1000+ models available |
| **Groq API** 🟡 | Free tier with rate limits | Ultra-fast inference on Llama/Mixtral |
| **Together AI** 🔵 | $25 free credit | Open-source model hosting |
| **Replicate** 🔵 | Free credits on signup | Run any open-source model via API |
| **Google AI Studio** 🟢 | Free Gemini API access | Rate-limited; for prototyping |

---

## 💻 Code Editors & IDEs

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **VS Code** 🟢 | Fully free, open-source | The standard; 50k+ extensions |
| **Cursor** 🟡 | Free tier with limited AI uses | VS Code fork; AI-first editing |
| **Zed** 🟢 | Free, open-source | Fast, minimal, Rust-based; collaborative |
| **Helix** 🟢 | Fully free, open-source | Modal editor (Vim-like); batteries included |
| **Neovim** 🟢 | Fully free, open-source | Extensible; large plugin ecosystem |
| **JetBrains IDEs** 🟡 | Free for students + open-source | Community Editions free (IntelliJ, PyCharm) |
| **Replit** 🟡 | Free tier for small projects | Browser-based; collaborative |
| **CodeSandbox** 🟢 | Free for personal use | Browser IDE; great for prototyping |
| **StackBlitz** 🟢 | Free for public projects | WebContainers in the browser |
| **Gitpod** 🟢 | 50 hrs/month free | Cloud dev environments |

---

## 🧪 API Testing & Mocking

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Bruno** 🟢 | Fully free, open-source | Local-first; no cloud sync (privacy) |
| **Hoppscotch** 🟢 | Free, open-source, self-hostable | Browser + desktop; Postman alternative |
| **Insomnia** 🟢 | Free tier available | REST/GraphQL/gRPC testing |
| **HTTPie** 🟢 | Free CLI + web UI | Clean, human-friendly HTTP client |
| **MockAPI** 🟢 | 1 project, 2 resources/project | Quick REST API mocking |
| **Mockoon** 🟢 | Fully free, open-source | Desktop mock server |
| **Beeceptor** 🟢 | 50 requests/day, no-code mock | Quick endpoint mocking |
| **Webhook.site** 🟢 | Free temporary webhook receiver | Debug webhooks instantly |

---

## 🖥️ Design — UI/UX

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Penpot** 🟢 | Fully free, open-source, self-hostable | Best Figma alternative; CSS Grid native |
| **Figma** 🟡 | 3 files, 2 editors, 30-day history | Industry standard; limited free tier |
| **Lunacy (Icons8)** 🟢 | Fully free; Windows/Mac/Linux; offline | Figma-like; built-in assets; MCP/AI support |
| **Framer** 🟡 | Free for 1 site, Framer branding | Best no-code web builder for designers |
| **Sketch** 🟡 | Free for individual designers | macOS only |
| **Whimsical** 🟢 | 4 files free | Flowcharts, wireframes, mind maps |
| **Miro** 🟢 | 3 editable boards | Whiteboard + collaboration |
| **FigJam** 🟡 | 3 files on Figma free plan | Collaborative whiteboarding |
| **Excalidraw** 🟢 | Fully free, open-source | Hand-drawn-style diagrams |
| **tldraw** 🟢 | Fully free, open-source | Infinite canvas; embeddable |
| **Uizard** 🟢 | Free tier; AI wireframe generation | Good for non-designers |
| **Visily** 🟢 | Free tier with AI features | Screenshot-to-wireframe |

---

## 🎨 Graphic Design & Image Editing

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Canva** 🟢 | Generous free tier; 250k templates | Best for quick graphics; no SVG export on free |
| **Affinity Suite** 🟢 | Fully free since Oct 2025 (via Canva account) | Designer + Photo + Publisher; pro-level |
| **GIMP** 🟢 | Fully free, open-source | Photoshop alternative; powerful |
| **Inkscape** 🟢 | Fully free, open-source | Vector; best free Illustrator alternative |
| **Krita** 🟢 | Fully free, open-source | Digital painting; 100+ brushes |
| **Photopea** 🟢 | Free in browser; all features | Handles PSD/XD/Sketch/AI files |
| **Vectr** 🟢 | Free vector editor in browser | Simple; collaborative |
| **Pixlr** 🟢 | Free in browser | AI-powered Photoshop-like editor |

---

## 🖼️ Icons, Illustrations & Assets

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Lucide** 🟢 | Fully free, open-source | Clean, consistent icon set |
| **Heroicons** 🟢 | Fully free, open-source | By Tailwind CSS team |
| **Tabler Icons** 🟢 | 5,000+ free SVG icons, open-source | Highly consistent; MIT license |
| **Phosphor Icons** 🟢 | Fully free, open-source | Flexible; multiple weights |
| **Feather Icons** 🟢 | Fully free, open-source | Minimal, clean design |
| **Iconify** 🟢 | 200k+ icons from 150+ sets, free API | Unified icon framework |
| **SVG Repo** 🟢 | 500k+ free SVGs | No attribution required (CC0) |
| **unDraw** 🟢 | Free open-source illustrations | Customizable color; MIT |
| **Storyset** 🟢 | Free animated illustrations | Attribution required on free |
| **Humaaans** 🟢 | Free people illustration library | Mix-and-match style |
| **Open Doodles** 🟢 | Free doodle-style illustrations | CC0 |
| **Blush Design** 🟡 | Free limited access | Customizable character illustrations |
| **LottieFiles** 🟡 | Free animated Lottie files | Lightweight animations |

---

## 📸 Stock Photos & Media

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Unsplash** 🟢 | Unlimited free high-res photos | No attribution required; API available |
| **Pexels** 🟢 | Unlimited free photos + videos | CC0 license |
| **Pixabay** 🟢 | Unlimited free photos, videos, music | CC0 |
| **Openverse** 🟢 | Creative Commons search engine | Search across multiple CC sources |
| **StockSnap.io** 🟢 | CC0 photos | No attribution needed |
| **Coverr** 🟢 | Free video footage | Attribution not required |
| **Mixkit** 🟢 | Free videos, music, sound effects | By Envato |
| **Freesound** 🟢 | Free audio/sound effects (CC) | Large community sound library |

---

## 🔤 Fonts

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Google Fonts** 🟢 | 1,500+ free fonts, open-source | The standard; CSS API |
| **Fontsource** 🟢 | NPM-based self-hosted fonts | No CDN dependency |
| **Font Squirrel** 🟢 | Free commercial-use fonts | Curated; web-font ready |
| **The League of Moveable Type** 🟢 | Free open-source type | Quality foundry fonts |
| **Bunny Fonts** 🟢 | Google Fonts-compatible, privacy-friendly | EU-hosted; drop-in replacement |
| **Open Foundry** 🟢 | Curated free open-source fonts | Quality over quantity |

---

## 🎬 Video & Animation

| Service | Free Tier | Notes |
|---|---|---|
| **DaVinci Resolve** 🟢 | Full professional editor, free | Industry-grade color grading; desktop |
| **Kdenlive** 🟢 | Fully free, open-source | Linux/Mac/Windows video editor |
| **CapCut** 🟢 | Free mobile/desktop editor | Popular for social media |
| **Handbrake** 🟢 | Free video converter, open-source | Transcoding |
| **OBS Studio** 🟢 | Free screen recorder + live streaming | The standard |
| **Rive** 🟢 | Free for 3 files | Interactive vector animation |
| **Lottie (Airbnb)** 🟢 | Free animation library format | JSON-based; web/mobile |
| **Runway** 🟡 | Limited free credits | AI video generation |

---

## 🎵 Music & Audio

| Service | Free Tier | Notes |
|---|---|---|
| **Audacity** 🟢 | Fully free, open-source | Industry standard audio editor |
| **LMMS** 🟢 | Fully free, open-source | DAW; music production |
| **Ardour** 🟢 | Free to compile; $1+ for binary | Professional DAW |
| **Freesound.org** 🟢 | Free CC audio samples | Community contributed |
| **ccMixter** 🟢 | Free Creative Commons music | Remix-friendly tracks |
| **Free Music Archive** 🟢 | Free/CC licensed music | Curated library |
| **Soundtrap** 🟡 | Free basic plan | Browser-based DAW |

---

## 📝 Productivity & Docs

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Notion** 🟢 | Unlimited pages, limited blocks on free | Best all-in-one; AI features on free |
| **Obsidian** 🟢 | Free for personal use, local-first | Markdown + graph view; plugin ecosystem |
| **Logseq** 🟢 | Fully free, open-source | Outliner + PKM; local-first |
| **Joplin** 🟢 | Fully free, open-source | Note-taking; end-to-end encryption |
| **Standard Notes** 🟢 | Free, end-to-end encrypted | Privacy-first note-taking |
| **Trello** 🟢 | Unlimited cards, 10 boards/workspace | Kanban; simple |
| **Google Docs/Sheets/Slides** 🟢 | Fully free, 15 GB storage | Collaborative; real-time |
| **LibreOffice** 🟢 | Fully free, open-source | Microsoft Office alternative |
| **OnlyOffice** 🟢 | Free, open-source, self-hostable | Strong DOCX/XLSX compatibility |
| **HackMD** 🟢 | Free collaborative Markdown | Real-time; good for technical docs |
| **Docusaurus** 🟢 | Free, open-source | Static doc site generator by Meta |
| **MkDocs + Material** 🟢 | Free, open-source | Beautiful doc sites from Markdown |
| **GitBook** 🟡 | Free for open-source/personal | Polished documentation hosting |
| **Mintlify** 🟡 | Free for 1 editor | Modern API docs |

---

## 📋 Project Management

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Linear** 🟢 | Unlimited members, 250 issues, 2 teams | Best issue tracker for dev teams |
| **ClickUp** 🟢 | Unlimited tasks, unlimited users | Feature-rich; good free tier |
| **Plane** 🟢 | Open-source, self-hostable; free cloud | Jira alternative; great DX |
| **Jira** 🟢 | 10 users free; unlimited projects | Industry standard; complex |
| **Asana** 🟢 | 15 users, unlimited tasks | Good for non-dev teams |
| **Basecamp** 🟡 | Free for personal use | Simple; opinionated |
| **Taskade** 🟢 | AI agents + tasks; free tier | AI-first; mind maps + tasks |
| **Height** 🟢 | Free for small teams | Clean; real-time collaboration |
| **Gitea Issues** 🟢 | Bundled with Gitea/Forgejo | Simple; Git-integrated |

---

## 💌 Forms & Surveys

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Tally** 🟢 | Unlimited forms, unlimited responses | No branding; Notion-like editor |
| **Formspark** 🟡 | 250 submissions/month free | Form backend; no own UI needed |
| **Typeform** 🟡 | 10 questions, 10 responses/month | Beautiful UX; limited free |
| **Google Forms** 🟢 | Fully free, unlimited | Simple; Google ecosystem |
| **Paperform** 🔵 | 14-day trial | E-commerce + forms |
| **Formspree** 🟢 | 50 submissions/month free | Form to email; no backend |
| **Static Forms** 🟢 | Open-source, self-hostable | Simple HTML form handler |

---

## 📈 Analytics

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Plausible (self-hosted)** 🟢 | Fully free when self-hosted | Privacy-first; no cookies |
| **Umami** 🟢 | Self-hosted, open-source; free cloud | Lightweight; privacy-friendly |
| **PostHog** 🟢 | 1M events/month free | Product analytics + session replay |
| **Mixpanel** 🟢 | 20M events/month free | Best free product analytics |
| **Google Analytics 4** 🟢 | Fully free | The standard; privacy concerns |
| **Fathom** 🔵 | No free tier; privacy-first alternative | Worth mentioning |
| **Hotjar** 🟢 | 35 sessions/day free | Heatmaps + session recordings |
| **Microsoft Clarity** 🟢 | Fully free, unlimited | Heatmaps + recordings by Microsoft |
| **Splitbee** 🟡 | Free for 1 site | Analytics + A/B testing |

---

## 🧰 Low-Code / No-Code

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Appsmith** 🟢 | Self-hosted, open-source; free cloud | Build internal tools; drag-and-drop |
| **Tooljet** 🟢 | Self-hosted, open-source | Retool alternative |
| **Budibase** 🟢 | Self-hosted, open-source | Internal apps + CRUD generators |
| **n8n** 🟢 | Self-hosted, open-source | Zapier/Make alternative; powerful |
| **Activepieces** 🟢 | Self-hosted, open-source | Open-source Zapier |
| **Baserow** 🟢 | Self-hosted, open-source; free cloud | Airtable alternative |
| **NocoDB** 🟢 | Self-hosted, open-source | Airtable on any database |
| **Zapier** 🟡 | 100 tasks/month free | The standard; limited free |
| **Make (Integromat)** 🟢 | 1,000 operations/month free | More powerful than Zapier |
| **Pocketbase** 🟢 | Fully free, open-source, single binary | Backend in one file; amazing for solo devs |
| **Directus** 🟢 | Self-hosted, open-source | Headless CMS + BaaS |
| **Strapi** 🟢 | Self-hosted, open-source | Headless CMS |
| **Payload CMS** 🟢 | Self-hosted, open-source | TypeScript-first headless CMS |

---

## 🛒 E-commerce

| Service | Free Tier | Notes |
|---|---|---|
| **Medusa.js** 🟢 | Self-hosted, open-source | Shopify alternative; Node.js |
| **Saleor** 🟢 | Self-hosted, open-source | GraphQL-first; enterprise-grade |
| **WooCommerce** 🟢 | Free plugin for WordPress | Most popular e-commerce; self-hosted |
| **Prestashop** 🟢 | Self-hosted, open-source | Full-featured e-commerce |

---

## 🔗 URL Shorteners & Link Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Dub.co** 🟢 | 25 links, 1k clicks/month; self-hostable | Open-source; analytics |
| **YOURLS** 🟢 | Self-hosted, open-source | Your Own URL Shortener |
| **Kutt** 🟢 | Self-hosted, open-source | Clean UI |
| **Bit.ly** 🟢 | 10 links/month free | The standard; branded links limited |
| **Rebrandly** 🟡 | 5 links, 500 clicks/month | Branded short links |

---

## 🧑‍💻 Learning & Education

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **The Odin Project** 🟢 | Fully free, open-source curriculum | Best free full-stack web dev course |
| **freeCodeCamp** 🟢 | Fully free; certifications | 3,000+ hours of content |
| **CS50 (Harvard / edX)** 🟢 | Free to audit | Best intro CS course ever made |
| **MIT OpenCourseWare** 🟢 | Fully free | Full MIT curriculum materials |
| **Khan Academy** 🟢 | Fully free | Math, CS, science |
| **Coursera** 🟡 | Audit most courses free | Certificates cost money |
| **fast.ai** 🟢 | Fully free | Best practical deep learning course |
| **Exercism** 🟢 | Free coding exercises + mentorship | 60+ programming languages |
| **LeetCode** 🟡 | Free for most problems | Interview prep; premium problems gated |
| **roadmap.sh** 🟢 | Free developer roadmaps | Visual learning paths |

---

## 🔧 Self-Hosted Software

> Run on your own server (VPS/Raspberry Pi/homelab) — completely free forever.

| Software | Category | Notes |
|---|---|---|
| ⭐ **Forgejo / Gitea** | Git hosting | GitHub replacement |
| **Nextcloud** | File storage/collaboration | Google Drive / Office replacement |
| **Immich** | Photo management | Google Photos replacement |
| **Bitwarden (Vaultwarden)** | Password manager | Free, open-source, tiny footprint |
| **Jellyfin** | Media server | Plex alternative |
| **Plex** | Media server | Free with ads; self-hosted |
| **Navidrome** | Music server | Spotify alternative (your library) |
| **FreshRSS** | RSS reader | Feedly alternative |
| **Miniflux** | RSS reader | Minimal; Go-based |
| **Wallabag** | Read-later | Pocket alternative |
| **Mealie** | Recipe manager | Self-hosted recipe app |
| **Home Assistant** | Home automation | The standard |
| **Uptime Kuma** | Uptime monitoring | Uptime Robot alternative |
| **Plausible** | Analytics | Self-hosted analytics |
| **Umami** | Analytics | Lightweight web analytics |
| **Grafana + Prometheus** | Monitoring | Full observability stack |
| **Portainer** | Container management | Docker/Kubernetes GUI |
| **Traefik** | Reverse proxy | Auto SSL; Docker-native |
| **Caddy** | Web server / reverse proxy | Automatic HTTPS; simple config |
| **Nginx Proxy Manager** | Reverse proxy | GUI for Nginx |
| **Pi-hole** | DNS ad blocker | Network-level ad blocking |
| **AdGuard Home** | DNS ad blocker | Pi-hole alternative |
| **WireGuard** | VPN | Fast, modern VPN protocol |
| **Headscale** | VPN mesh | Self-hosted Tailscale |
| **Pocketbase** | Backend | Single binary backend |
| **Directus** | Headless CMS | Database GUI + API |
| **Ghost** | Blogging | WordPress alternative |
| **WriteFreely** | Blogging | Federated; minimalist |
| **Matomo** | Analytics | GDPR-compliant |
| **Mattermost** | Team chat | Slack alternative |
| **Rocket.Chat** | Team chat | Self-hosted Slack |
| **Element (Matrix)** | Chat | Decentralized messaging |
| **Jitsi Meet** | Video calls | Zoom alternative |
| **Minio** | Object storage | S3-compatible; self-hosted |
| **Seafile** | File sync | Dropbox alternative |
| **Syncthing** | File sync | P2P; no server needed |

---

## 🛡️ VPN & Tunneling

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare Tunnel** 🟢 | Free; expose local services to internet | No open ports; no public IP needed |
| **Tailscale** 🟢 | 3 users, 100 devices | WireGuard mesh VPN; magical |
| **Ngrok** 🟡 | 1 tunnel, random URL, limited bandwidth | The classic HTTP tunnel |
| **LocalTunnel** 🟢 | Fully free, open-source | Simple HTTP tunnel |
| **WireGuard** 🟢 | Self-hosted VPN, open-source | Fast, modern, free protocol |
| **Headscale** 🟢 | Self-hosted Tailscale control server | Run your own Tailscale |
| **ZeroTier** 🟢 | 25 devices free | SDN/VPN mesh |
| **ProtonVPN** 🟢 | Free tier (slower servers) | Privacy-focused; no logs |

---

## 🌐 Browser & Scraping Tools

| Service | Free Tier | Notes |
|---|---|---|
| **Playwright** 🟢 | Fully free, open-source | Browser automation; multi-browser |
| **Puppeteer** 🟢 | Fully free, open-source | Chrome automation by Google |
| **Selenium** 🟢 | Fully free, open-source | The original; all browsers |
| **Scrapy** 🟢 | Fully free, open-source | Python web scraping framework |
| **BeautifulSoup** 🟢 | Fully free, open-source | Python HTML parsing |
| **Crawlee** 🟢 | Fully free, open-source | Node.js scraping framework by Apify |
| **ScrapingBee** 🔵 | 1,000 free credits | Headless browser API |
| **Browserless** 🟡 | Free self-hosted | Headless Chrome as a service |

---

## 🪝 Webhooks & Automation

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **n8n** 🟢 | Self-hosted, open-source | Most powerful free automation |
| **Activepieces** 🟢 | Self-hosted, open-source | Clean Zapier alternative |
| **Pipedream** 🟢 | 10k events/month free | Code-first automation |
| **Zapier** 🟡 | 100 tasks/month | The standard; very limited free |
| **Make (Integromat)** 🟢 | 1,000 ops/month | More flexible than Zapier |
| **IFTTT** 🟢 | 3 applets free | Simple triggers and actions |
| **Webhook.site** 🟢 | Free temporary webhook inspector | Debug and test webhooks |

---

## 🧭 Miscellaneous Dev Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Cloudflare** 🟢 | CDN + DNS + Workers + R2 + D1 + Tunnels + Email | One account; enormous free value |
| **Postman** 🟢 | Free for individuals | API platform; collections |
| **Insomnia** 🟢 | Free local client | REST/GraphQL/gRPC |
| **DBeaver Community** 🟢 | Free, open-source DB GUI | 80+ databases; everything free |
| **TablePlus** 🟡 | Limited free tier | Clean UI; macOS/Windows |
| **lazygit** 🟢 | Free, open-source terminal Git UI | Best TUI for Git |
| **Gitflow** 🟢 | Free Git branching model | CLI tooling |
| **LocalWP** 🟢 | Free local WordPress dev | No Docker needed |
| **Warp Terminal** 🟢 | Free for individuals | AI-native terminal |
| **iTerm2** 🟢 | Free for macOS | The standard Mac terminal |
| **WezTerm** 🟢 | Fully free, cross-platform | GPU-accelerated; Lua config |
| **Fig (now Amazon Q)** 🟡 | Autocomplete for terminal | Limited free tier |
| **Starship** 🟢 | Free, open-source terminal prompt | Blazing fast; cross-shell |
| **tldr-pages** 🟢 | Free, community-maintained | Simplified man pages |
| **Oh My Zsh** 🟢 | Free, open-source | Zsh plugin/theme framework |
| **Biome** 🟢 | Free, open-source | Fast JS/TS linter + formatter |
| **ESLint** 🟢 | Free, open-source | JavaScript linting |
| **Prettier** 🟢 | Free, open-source | Code formatter |
| **Husky** 🟢 | Free, open-source | Git hooks made easy |
| **Conventional Commits** 🟢 | Free specification | Commit message standard |
| **Semantic Release** 🟢 | Free, open-source | Automated versioning + changelog |
| **Changesets** 🟢 | Free, open-source | Monorepo versioning |
| **Turborepo** 🟢 | Free, open-source (Vercel) | Monorepo build system |
| **Nx** 🟢 | Free, open-source | Monorepo tooling |
| **Vite** 🟢 | Free, open-source | Fastest frontend build tool |
| **Parcel** 🟢 | Free, open-source | Zero-config bundler |
| **esbuild** 🟢 | Free, open-source | Fastest JS bundler |

---

## 🏆 The Ultimate Zero-Cost Stack

For a developer building real projects at $0:

| Layer | Best Pick |
|---|---|
| **VPS** | Oracle Cloud Always Free (ARM, 4 CPU, 24 GB) |
| **DNS** | Cloudflare Free |
| **CDN + SSL** | Cloudflare Free |
| **Domain** | eu.org subdomain or is-a.dev |
| **Git Hosting** | Codeberg |
| **CI/CD** | Woodpecker CI (self-hosted on Forgejo) |
| **App Deployment** | Cloudflare Pages (static) / Render (dynamic) |
| **Database** | Supabase (Postgres + Auth + Storage) or Neon |
| **Object Storage** | Cloudflare R2 (10 GB, zero egress) |
| **Auth** | Supabase Auth or Clerk (10k MAU) |
| **Email Forwarding** | Cloudflare Email Routing |
| **Transactional Email** | Resend (3,000/month) |
| **Monitoring** | Sentry (5k errors) + Uptime Kuma (self-hosted) |
| **Analytics** | Umami (self-hosted) or Plausible |
| **Design** | Penpot or Lunacy |
| **Icons** | Lucide + Iconify |
| **Photos** | Unsplash / Pexels |
| **Fonts** | Google Fonts / Bunny Fonts |
| **AI Assistant** | Claude / ChatGPT / Gemini |
| **AI Coding** | Codeium (unlimited) |
| **Editor** | VS Code |
| **Project Management** | Linear (free) or Plane (self-hosted) |
| **Automation** | n8n (self-hosted) |
| **Tunnel** | Cloudflare Tunnel (for self-hosted services) |

---

## 📰 CMS & Blogging

### Headless CMS

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Sanity** 🟢 | 20 users, 10k documents, 500k API requests/month | Most generous free seats; real-time collab |
| **Strapi** 🟢 | Self-hosted, open-source | Most popular headless CMS; Node.js |
| **Directus** 🟢 | Self-hosted, open-source | Works on any SQL database |
| **Payload CMS** 🟢 | Self-hosted, open-source | TypeScript-first; modern architecture |
| **Contentful** 🟡 | 5 users, 25k records, 2 locales | Industry standard; limited free |
| **Prismic** 🟢 | 1 user, unlimited docs, 4M API calls/month | Generous API calls on free |
| **Storyblok** 🟢 | 1 user, visual editor, 250 GB traffic/month | Best visual editor |
| **TinaCMS** 🟢 | 2 users, open-source, Git-backed | Markdown/MDX; free for small projects |
| **DatoCMS** 🟡 | 300 records, 100k API calls/month | GraphQL-native |
| **Hygraph** 🟡 | Free tier for small projects | GraphQL-first |

### Traditional / Blog CMS

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **WordPress.org** 🟢 | Self-hosted, fully free | Powers 43% of the web; infinite plugins |
| **Ghost** 🟢 | Self-hosted, open-source | Best for newsletters + paid memberships |
| **Hugo** 🟢 | Fully free, open-source | Fastest static site generator |
| **Jekyll** 🟢 | Fully free, open-source | GitHub Pages native |
| **Astro** 🟢 | Fully free, open-source | Best modern static site builder |
| **Eleventy (11ty)** 🟢 | Fully free, open-source | Zero-config; minimal |
| **Hexo** 🟢 | Fully free, open-source | Node.js static blog generator |
| **Zola** 🟢 | Fully free, open-source | Rust-based; single binary |
| **WriteFreely** 🟢 | Self-hosted, open-source | Federated Markdown blogging |
| **Publii** 🟢 | Free desktop app; static output | No server needed; great for beginners |

---

## 🧪 Testing & QA

### End-to-End & Browser Testing

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Playwright** 🟢 | Fully free, open-source | Microsoft; best cross-browser E2E |
| **Cypress** 🟢 | Open-source; free cloud tier limited | Best DX for E2E; dashboard limited on free |
| **Selenium** 🟢 | Fully free, open-source | The original; all browsers |
| **Puppeteer** 🟢 | Fully free, open-source | Chrome automation |
| **WebdriverIO** 🟢 | Fully free, open-source | Cross-browser; all frameworks |

### Unit & Integration Testing

| Service | Free Tier | Notes |
|---|---|---|
| **Vitest** 🟢 | Fully free, open-source | Vite-native; fast |
| **Jest** 🟢 | Fully free, open-source | The standard for JS/TS |
| **Pytest** 🟢 | Fully free, open-source | Python testing standard |
| **Go Test** 🟢 | Built into Go; fully free | Native; no dependencies |

### Performance & Load Testing

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **k6** 🟢 | Open-source, self-hosted; free cloud limited | Best modern load testing |
| **Apache JMeter** 🟢 | Fully free, open-source | The classic; heavy but powerful |
| **Locust** 🟢 | Fully free, open-source | Python-based; easy scripting |
| **Artillery** 🟢 | Open-source; free cloud tier | Modern; YAML/JS scenarios |

### Test Management

| Service | Free Tier | Notes |
|---|---|---|
| **Qase** 🟢 | 3 users, all core features, 500MB attachments | Full-featured free test management |
| **Tuskr** 🟢 | Fully featured free tier; SSO + 2FA included | Best free tier in category |
| **TestLink** 🟢 | Self-hosted, open-source | Classic; requires own server |
| **Kiwi TCMS** 🟢 | Self-hosted, open-source | Django-based |

### API & Debugging

| Service | Free Tier | Notes |
|---|---|---|
| **Requestly** 🟢 | Open-source Chrome extension | Intercept/mock/redirect HTTP |
| **Webhook.site** 🟢 | Free temp webhook receiver | Instant webhook debugging |
| **Mailpit** 🟢 | Self-hosted, open-source | Email testing in dev |
| **Mailtrap** 🟡 | 1,000 emails/month free | Email sandbox testing |

---

## 🔑 Security & Privacy

### Password Managers

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Bitwarden** 🟢 | Unlimited passwords, unlimited devices, open-source | Gold standard; self-hostable |
| **Proton Pass** 🟢 | Unlimited passwords, 10 email aliases, Swiss law | Best privacy-focused option |
| **Vaultwarden** 🟢 | Self-hosted Bitwarden server; tiny footprint | Runs on Raspberry Pi; ~50 MB RAM |
| **KeePassXC** 🟢 | Offline, open-source; no server needed | Ideal for air-gapped setups |
| **Passbolt** 🟢 | Self-hosted, open-source; team sharing | Best for team vault management |

### Privacy Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Proton Mail** 🟢 | 1 GB storage, 1 address, end-to-end encrypted | Swiss law; no ads |
| **Tutanota** 🟢 | 1 GB, encrypted; free plan | German jurisdiction |
| **SimpleLogin** 🟢 | 10 email aliases free | Email masking; open-source |
| **AnonAddy** 🟢 | 20 aliases/month, unlimited bandwidth | Email forwarding with privacy |
| **Proton VPN** 🟢 | Free tier (limited servers, no logs) | Best free VPN; no bandwidth cap |
| **Pi-hole** 🟢 | Self-hosted; network ad blocking | DNS-level; free |
| **AdGuard Home** 🟢 | Self-hosted; DNS ad blocking + privacy | Pi-hole alternative |
| **uBlock Origin** 🟢 | Free browser extension | Best ad blocker; lightweight |
| **Privacy Badger** 🟢 | Free browser extension | EFF-made tracker blocker |

### Vulnerability & Security Scanning

| Service | Free Tier | Notes |
|---|---|---|
| **Snyk** 🟡 | Free for open-source; limited private | Dependency vulnerability scanning |
| **Trivy** 🟢 | Fully free, open-source | Container & IaC scanning |
| **OWASP ZAP** 🟢 | Fully free, open-source | Web app security testing |
| **Semgrep** 🟢 | Free for open-source | Static code analysis; fast |
| **Grype** 🟢 | Fully free, open-source | Container image vulnerability scanner |
| **Gitleaks** 🟢 | Fully free, open-source | Secrets scanner for Git repos |
| **Trufflehog** 🟢 | Fully free, open-source | Find leaked secrets in git history |

---

## 💬 Community & Forum Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Discourse** 🟢 | Self-hosted, open-source | The standard for community forums |
| **Flarum** 🟢 | Self-hosted, open-source | Lightweight; PHP-based |
| **NodeBB** 🟢 | Self-hosted, open-source | Real-time; plugin-rich |
| **Revolt** 🟢 | Self-hosted, open-source | Discord alternative |
| **Zulip** 🟢 | Self-hosted, open-source; free cloud | Threaded chat; great for async teams |
| **Mattermost** 🟢 | Self-hosted, open-source; free cloud | Slack alternative; full-featured |
| **Matrix + Element** 🟢 | Decentralized; self-hosted or matrix.org | Federated; end-to-end encrypted |
| **Rocket.Chat** 🟢 | Self-hosted, open-source | Enterprise Slack alternative |
| **Chatwoot** 🟢 | Self-hosted, open-source | Customer support chat |
| **Gitter** 🟢 | Free for public rooms | Dev-focused; Markdown support |

---

## 📡 API & Backend Services

### Backend-as-a-Service (BaaS)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Supabase** 🟢 | PostgreSQL + Auth + Storage + Realtime + Edge | Best all-in-one free BaaS |
| **Firebase** 🟢 | Realtime DB, Auth 50k MAU, Functions, Hosting | Google; mobile-first |
| **Pocketbase** 🟢 | Self-hosted, single binary, fully free | SQLite backend; no infra needed |
| **Appwrite** 🟢 | Self-hosted, open-source; generous cloud free | Auth, DB, Storage, Functions |
| **Nhost** 🟢 | GraphQL + PostgreSQL + Auth + Storage | Hasura-based; free tier |

### API Gateway & Management

| Service | Free Tier | Notes |
|---|---|---|
| **Kong** 🟢 | Self-hosted, open-source | The standard API gateway |
| **Traefik** 🟢 | Self-hosted, open-source | Modern reverse proxy + API gateway |
| **Hoppscotch** 🟢 | Open-source API client | Self-hostable Postman alternative |
| **Swagger / OpenAPI** 🟢 | Free tooling, open spec | API documentation standard |
| **Scalar** 🟢 | Free, open-source | Beautiful API reference docs |

### Realtime & WebSockets

| Service | Free Tier | Notes |
|---|---|---|
| **Soketi** 🟢 | Self-hosted, open-source | Pusher-compatible WebSocket server |
| **Supabase Realtime** 🟢 | Part of Supabase free tier | Postgres change streams |
| **Ably** 🟡 | 6M messages/month, 200 connections | Managed WebSocket service |
| **Pusher** 🟡 | 200k messages/day, 100 connections | The classic; limited free |

---

## 🏠 Homelab & Self-Hosting Infrastructure

| Software | Category | Notes |
|---|---|---|
| ⭐ **Proxmox VE** 🟢 | Hypervisor | Free bare-metal VM + LXC manager |
| **TrueNAS SCALE** 🟢 | NAS OS | ZFS storage; apps via Kubernetes |
| **Unraid** 🔵 | NAS OS | Paid license; popular in homelab |
| **OpenMediaVault** 🟢 | NAS OS | Debian-based; lightweight |
| **CasaOS** 🟢 | Homelab dashboard | Simple Docker app launcher |
| **Portainer** 🟢 | Container management | Docker/K8s GUI |
| **Yacht** 🟢 | Container management | Lightweight Portainer alternative |
| **Dockge** 🟢 | Docker Compose manager | Modern; self-hosted |
| **Traefik** 🟢 | Reverse proxy | Automatic SSL; Docker labels |
| **Caddy** 🟢 | Web server / reverse proxy | Auto HTTPS; clean config |
| **Nginx Proxy Manager** 🟢 | Reverse proxy | GUI for Nginx + Let's Encrypt |
| **Homer** 🟢 | Dashboard | Static self-host dashboard |
| **Dasherr** 🟢 | Dashboard | Lightweight service dashboard |
| **Homarr** 🟢 | Dashboard | Feature-rich homelab dashboard |
| **Heimdall** 🟢 | Dashboard | Clean app launcher |
| **Flame** 🟢 | Dashboard | Minimal startpage |
| **Netdata** 🟢 | Monitoring | Real-time system monitoring |
| **Glances** 🟢 | Monitoring | Lightweight system overview |
| **Scrutiny** 🟢 | Disk monitoring | S.M.A.R.T. monitoring |
| **Watchtower** 🟢 | Container updates | Auto-update Docker containers |
| **Diun** 🟢 | Container updates | Docker image update notifier |
| **Duplicati** 🟢 | Backups | Encrypted cloud backups |
| **Restic** 🟢 | Backups | Fast, secure backup tool |
| **BorgBackup** 🟢 | Backups | Deduplicating backup |
| **Paperless-ngx** 🟢 | Document management | Scan + OCR + organize documents |
| **Mealie** 🟢 | Recipe manager | Self-hosted recipe app |
| **Grocy** 🟢 | Household manager | Groceries + chores + inventory |
| **Tandoor Recipes** 🟢 | Recipe manager | Alternative to Mealie |
| **Linkding** 🟢 | Bookmarks | Minimal bookmark manager |
| **Shaarli** 🟢 | Bookmarks | Lightweight; no database |
| **Wallabag** 🟢 | Read-later | Self-hosted Pocket/Instapaper |
| **Komga** 🟢 | Comics / ebooks | Comic server with reader |
| **Kavita** 🟢 | Ebooks | Reading server for books/manga |
| **Audiobookshelf** 🟢 | Audiobooks/Podcasts | Self-hosted Audible |
| **Vaultwarden** 🟢 | Password manager | Bitwarden API-compatible server |
| **Authelia** 🟢 | SSO / 2FA | Self-hosted auth portal |
| **Authentik** 🟢 | Identity provider | Self-hosted SSO / OIDC / SAML |

---

## 🌐 Networking Tools

| Software | Category | Notes |
|---|---|---|
| ⭐ **WireGuard** 🟢 | VPN | Fast, modern; built into Linux kernel |
| **Tailscale** 🟢 | Mesh VPN | 3 users, 100 devices free; WireGuard-based |
| **Headscale** 🟢 | Self-hosted Tailscale | Your own coordination server |
| **ZeroTier** 🟢 | Mesh VPN | 25 devices free; SDN |
| **OpenWRT** 🟢 | Router firmware | Free; runs on 1,000+ devices |
| **pfSense CE** 🟢 | Firewall / router | FreeBSD-based; enterprise-grade |
| **OPNsense** 🟢 | Firewall / router | pfSense fork; better UI |
| **Pi-hole** 🟢 | DNS ad blocker | Network-level; free |
| **AdGuard Home** 🟢 | DNS ad blocker | Better UI; more DNS options |
| **Technitium DNS** 🟢 | DNS server | Self-hosted; DoH/DoT support |
| **Unbound** 🟢 | DNS resolver | Validating, recursive resolver |
| **ntopng** 🟡 | Network traffic | Free community edition |
| **LibreNMS** 🟢 | Network monitoring | Autodiscovery; SNMP-based |
| **Zabbix** 🟢 | IT monitoring | Enterprise-grade; fully free |
| **Nagios Core** 🟢 | Infrastructure monitoring | The classic; community version |

---

## 📱 Mobile Development

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Expo** 🟢 | Free for personal; cloud builds limited | Best React Native DX |
| **React Native** 🟢 | Fully free, open-source | Cross-platform mobile |
| **Flutter** 🟢 | Fully free, open-source | Google; Dart-based; iOS + Android + Web |
| **Capacitor** 🟢 | Fully free, open-source | Web-to-native; Ionic-backed |
| **Tauri** 🟢 | Fully free, open-source | Web-based desktop + mobile apps |
| **Fastlane** 🟢 | Fully free, open-source | Automate app releases |
| **Firebase App Distribution** 🟢 | Free beta distribution | Test builds to testers |
| **Diawi** 🟢 | Free iOS/Android beta distribution | Upload and share app builds |
| **TestFlight** 🟢 | Free iOS beta testing (via Apple) | Official Apple beta platform |

---

## 🎓 Developer Education & References

| Resource | Type | Notes |
|---|---|---|
| ⭐ **MDN Web Docs** 🟢 | Web reference | The definitive web platform docs |
| **DevDocs.io** 🟢 | Offline docs | 200+ tech docs; works offline |
| **The Odin Project** 🟢 | Course | Best free full-stack web dev path |
| **freeCodeCamp** 🟢 | Course | 3,000+ hours; certifications |
| **CS50 (Harvard)** 🟢 | Course | Best intro CS course; free to audit |
| **fast.ai** 🟢 | Course | Best practical deep learning |
| **Exercism** 🟢 | Practice | Coding exercises + human mentorship |
| **roadmap.sh** 🟢 | Roadmaps | Visual dev learning paths |
| **Missing Semester (MIT)** 🟢 | Course | Essential dev tools not taught in CS |
| **Open.mit.edu** 🟢 | University | Full MIT curriculum |
| **Khan Academy** 🟢 | Education | Math + CS + science |
| **LeetCode** 🟡 | Interview prep | Most problems free; premium gated |
| **HackerRank** 🟢 | Practice | Free coding challenges |
| **Codewars** 🟢 | Practice | Kata-style challenges |
| **Regex101** 🟢 | Tool | Live regex tester + explainer |
| **Crontab.guru** 🟢 | Tool | Cron expression editor |
| **JSON Crack** 🟢 | Tool | Visualize JSON/YAML/XML as graph |
| **transform.tools** 🟢 | Tool | Convert between data formats |
| **ExplainShell** 🟢 | Tool | Explain any shell command |
| **ShellCheck** 🟢 | Tool | Shell script linter |
| **OverAPI** 🟢 | Cheat sheets | Quick API/language references |
| **QuickRef.me** 🟢 | Cheat sheets | Developer quick references |

---

## 🖨️ Infrastructure as Code (IaC)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Terraform / OpenTofu** 🟢 | Fully free, open-source | OpenTofu is the community fork |
| **Pulumi** 🟢 | 200k resources/month free | Any language for IaC |
| **Ansible** 🟢 | Fully free, open-source | Agentless automation |
| **Chef / Puppet** 🟢 | Open-source versions free | Config management |
| **Crossplane** 🟢 | Fully free, open-source | Kubernetes-native IaC |
| **CDK (AWS)** 🟢 | Free open-source library | TypeScript/Python IaC for AWS |

---

## 🐧 Linux & Server Tools

| Software | Category | Notes |
|---|---|---|
| ⭐ **Ubuntu Server** 🟢 | OS | The standard Linux server OS |
| **Debian** 🟢 | OS | Rock-solid; minimal footprint |
| **Alpine Linux** 🟢 | OS | 5 MB base image; perfect for containers |
| **Fedora Server** 🟢 | OS | Cutting-edge; Red Hat upstream |
| **CentOS Stream** 🟢 | OS | RHEL upstream; enterprise-ish |
| **tmux** 🟢 | Terminal multiplexer | Sessions, windows, panes |
| **Zsh + Oh My Zsh** 🟢 | Shell | Enhanced shell experience |
| **Fish Shell** 🟢 | Shell | User-friendly; smart completions |
| **Starship** 🟢 | Prompt | Blazing fast cross-shell prompt |
| **fzf** 🟢 | Fuzzy finder | Fuzzy search for files, history |
| **bat** 🟢 | Better cat | Syntax highlighting + Git integration |
| **eza / exa** 🟢 | Better ls | Modern file lister |
| **ripgrep (rg)** 🟢 | Better grep | 10x faster than grep |
| **fd** 🟢 | Better find | Simple, fast file finder |
| **dust** 🟢 | Better du | Disk usage visualizer |
| **btop** 🟢 | Better top | Beautiful resource monitor |
| **ncdu** 🟢 | Disk usage | Interactive disk usage analyzer |
| **httpie** 🟢 | HTTP client | Human-friendly curl |
| **curl** 🟢 | HTTP client | Universal; pre-installed everywhere |
| **jq** 🟢 | JSON processor | The standard JSON CLI tool |
| **yq** 🟢 | YAML processor | Like jq for YAML |
| **rsync** 🟢 | File sync | Incremental remote file transfers |
| **mosh** 🟢 | SSH replacement | Works over flaky connections |
| **asdf** 🟢 | Version manager | Manage all language runtimes |
| **mise (formerly rtx)** 🟢 | Version manager | Faster asdf alternative |
| **nvm / pnpm / Bun** 🟢 | Node version/package | Multiple free Node.js tools |

---

## 📲 Social & Communication (Privacy-First)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Signal** 🟢 | Free end-to-end encrypted messaging | Gold standard for private comms |
| **Element (Matrix)** 🟢 | Free; self-hostable | Decentralized; federated |
| **Session** 🟢 | Free; no phone number required | No metadata; blockchain-based |
| **Briar** 🟢 | Free; P2P; works without internet | Tor-routed; extreme privacy |
| **SimpleX** 🟢 | Free; no user IDs at all | Most private mainstream messenger |
| **Mastodon** 🟢 | Free; self-hostable | Federated Twitter/X alternative |
| **Lemmy** 🟢 | Free; self-hostable | Federated Reddit alternative |
| **Pixelfed** 🟢 | Free; self-hostable | Federated Instagram alternative |
| **PeerTube** 🟢 | Free; self-hostable | Federated YouTube alternative |
| **Nostr** 🟢 | Free; decentralized | Open protocol; censorship-resistant |

---

## 💰 Finance & Business (Free Tier)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Hledger** 🟢 | Fully free, open-source | Plain text accounting |
| **GnuCash** 🟢 | Fully free, open-source | Desktop accounting; double-entry |
| **Firefly III** 🟢 | Self-hosted, open-source | Personal finance manager |
| **Actual Budget** 🟢 | Self-hosted, open-source | Zero-based budgeting |
| **Invoice Ninja** 🟢 | Self-hosted, open-source | Invoicing + time tracking |
| **Crater** 🟢 | Self-hosted, open-source | Invoices + payments |
| **ERPNext** 🟢 | Self-hosted, open-source | Full ERP + accounting |
| **Odoo Community** 🟢 | Self-hosted, open-source | CRM + ERP + accounting |
| **Stripe** 🟢 | No monthly fee; 2.9% + 30¢/transaction | Best payments API; free to start |
| **LemonSqueezy** 🟢 | No monthly fee; % per transaction | Merchant of record; simple |

---

## 🔬 AI/ML Development

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Hugging Face** 🟢 | Host models + datasets + Spaces; free | The GitHub for AI |
| **Google Colab** 🟢 | Free GPU notebooks (limited) | T4 GPU; Jupyter in browser |
| **Kaggle Kernels** 🟢 | Free GPU notebooks; datasets | 30 GPU hrs/week free |
| **Ollama** 🟢 | Run LLMs locally; fully free | Llama, Mistral, Phi, Gemma |
| **LM Studio** 🟢 | Run LLMs locally; free desktop app | GUI for local models |
| **ComfyUI** 🟢 | Self-hosted Stable Diffusion | Node-based image gen workflow |
| **AUTOMATIC1111** 🟢 | Self-hosted Stable Diffusion | The classic SD web UI |
| **Jan** 🟢 | Local AI desktop app; fully free | Privacy-first Ollama alternative |
| **AnythingLLM** 🟢 | Self-hosted RAG + LLM | Chat with your own documents |
| **Langchain** 🟢 | Free, open-source | LLM application framework |
| **LlamaIndex** 🟢 | Free, open-source | Data framework for LLMs |
| **Weights & Biases** 🟡 | Free for 1 user | ML experiment tracking |
| **MLflow** 🟢 | Self-hosted, open-source | ML lifecycle management |
| **DVC** 🟢 | Free, open-source | Data version control |

---

## ✍️ Writing & Grammar

### AI Writing Assistants
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Claude** 🟢 | Sonnet access; daily limits | Best natural prose; long-form strength |
| **ChatGPT** 🟢 | GPT-4o; ~20 msgs/day | Most versatile; best all-rounder |
| **Google Gemini** 🟢 | 2.0 Flash; Google Docs integration | Free Docs/Gmail/Drive integration |
| **Grammarly** 🟢 | Grammar, spelling, tone, clarity | Free tier catches most errors |
| **QuillBot** 🟢 | Paraphraser + summarizer | Free tier; best paraphrasing tool |
| **Wordtune** 🟢 | Sentence rewriter; daily rewrites | Free tier; clarity improvement |
| **Rytr** 🟢 | 10,000 chars/month | Templates for blogs, ads, emails |
| **Copy.ai** 🟢 | 2,000 words/month | Short-form marketing copy |
| **Writesonic** 🟢 | Limited daily gens | SEO-friendly content |
| **HemingwayApp** 🟢 | Free web editor | Readability + clarity checker |
| **LanguageTool** 🟢 | Grammar + style, open-source | 30+ languages; browser extension |
| **ProWritingAid** 🟡 | 500 words/check free | Deep style analysis |

### Writing Apps (Distraction-Free)
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Obsidian** 🟢 | Free for personal; local-first | Best PKM + writing; Markdown |
| **Logseq** 🟢 | Fully free, open-source | Outliner; local-first |
| **Zettlr** 🟢 | Fully free, open-source | Academic Markdown editor |
| **Typora** 🔵 | Free beta ended; $15 one-time | Best Markdown WYSIWYG |
| **Mark Text** 🟢 | Fully free, open-source | Typora alternative |
| **ghostwriter** 🟢 | Fully free, open-source | KDE Markdown editor |
| **FocusWriter** 🟢 | Fully free, open-source | Distraction-free writing |
| **WriteMonkey** 🟢 | Free (donationware) | Minimal Markdown writing |
| **iA Writer** 🔵 | Paid; mentioned for reference | Minimalist; great UX |
| **Manuskript** 🟢 | Fully free, open-source | Novel planning + writing |
| **Bibisco** 🟢 | Free community edition | Novelist software |
| **novelWriter** 🟢 | Fully free, open-source | Long-form fiction writing |
| **Scrivener** 🔵 | 30-day free trial | Industry standard for authors |

### Reference & Citation Management
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Zotero** 🟢 | Fully free, open-source | Best reference manager |
| **Mendeley** 🟢 | Free; 2 GB cloud storage | Academic; PDF annotation |
| **JabRef** 🟢 | Fully free, open-source | BibTeX manager |
| **Citavi** 🟡 | Free for projects <100 refs | Knowledge organizer |

---

## 📣 Marketing & SEO

### SEO Tools
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Google Search Console** 🟢 | Fully free | The ground truth for your site's SEO |
| **Ahrefs Webmaster Tools** 🟢 | Free for your own sites | Backlinks + site audit |
| **Semrush** 🟡 | 10 queries/day free | Keyword research; limited free |
| **Ubersuggest** 🟢 | 3 searches/day free | Keyword + competitor research |
| **Google Analytics 4** 🟢 | Fully free | Traffic analytics |
| **Screaming Frog SEO Spider** 🟡 | Free up to 500 URLs | Technical SEO crawler |
| **Answer the Public** 🟡 | 3 searches/day free | Question-based keyword research |
| **Google Trends** 🟢 | Fully free | Trend research |
| **PageSpeed Insights** 🟢 | Fully free | Core Web Vitals checker |
| **GTmetrix** 🟢 | 3 tests/day free | Performance analysis |
| **Lighthouse** 🟢 | Built into Chrome; fully free | Performance + SEO + accessibility |
| **Schema Markup Validator** 🟢 | Fully free, by Google | Structured data testing |

### Social Media Scheduling
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Buffer** 🟢 | 3 channels, 10 scheduled posts | Cleanest free scheduling tool |
| **Later** 🟢 | 1 social set, 14 posts/profile/month | Best for Instagram planning |
| **Publer** 🟢 | 5 accounts, 10 scheduled posts | All major platforms |
| **Typefully** 🟢 | Free for X/Twitter scheduling | Best for Twitter/X threads |
| **Metricool** 🟢 | 1 brand, basic analytics | Free scheduling + analytics |
| **Hootsuite** 🟡 | 2 accounts, 5 scheduled posts | Limited but functional free tier |
| **Postiz** 🟢 | Open-source, self-hostable | Buffer alternative; self-host |
| **Mixpost** 🟢 | Open-source, self-hostable | Laravel-based; own your data |

### Email Marketing
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Brevo** 🟢 | 300 emails/day, unlimited contacts | Best free email marketing |
| **Mailchimp** 🟢 | 500 contacts, 1,000 sends/month | The standard |
| **MailerLite** 🟢 | 1,000 subscribers, 12,000 emails/month | Better than Mailchimp free |
| **Loops** 🟢 | Free for up to 1,000 contacts | Modern; built for SaaS |
| **Buttondown** 🟢 | Free up to 100 subscribers | Developer-friendly newsletter |
| **Substack** 🟢 | Free; 10% cut on paid subs | Newsletter + monetization |
| **Beehiiv** 🟢 | Free up to 2,500 subscribers | Best newsletter growth platform |
| **Ghost** 🟢 | Self-hosted; newsletter + membership | Free when self-hosted |

### Analytics & SEO
| Service | Free Tier | Notes |
|---|---|---|
| **Google Tag Manager** 🟢 | Fully free | Tag management without dev help |
| **Cloudflare Web Analytics** 🟢 | Privacy-first; no cookies | Included in Cloudflare free |
| **Hotjar** 🟢 | 35 sessions/day free | Heatmaps + recordings |
| **Microsoft Clarity** 🟢 | Fully free, unlimited | Heatmaps + session replays |
| **Pirsch Analytics** 🟡 | Free for 1 site, 10k views/month | Privacy-first; clean UI |
| **Fathom** 🔵 | No free tier; worth noting | $14/month privacy analytics |

---

## 🎨 3D, Game Dev & Creative Tools

### 3D Modeling & Animation
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Blender** 🟢 | Fully free, open-source | Professional 3D suite; industry-grade |
| **FreeCAD** 🟢 | Fully free, open-source | Parametric CAD modeling |
| **OpenSCAD** 🟢 | Fully free, open-source | Programmer's CAD tool |
| **Wings 3D** 🟢 | Fully free, open-source | Subdivision modeler |
| **MeshLab** 🟢 | Fully free, open-source | 3D mesh processing |
| **Meshmixer** 🟢 | Free (Autodesk) | 3D mesh sculpting |
| **Tinkercad** 🟢 | Free (Autodesk, browser-based) | Beginner 3D + electronics |
| **Spline** 🟡 | Free tier available | 3D for the web; browser-based |

### Game Development
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Godot Engine** 🟢 | Fully free, open-source | Best free game engine; 2D + 3D |
| **Unity** 🟡 | Free Personal for <$200k/yr revenue | Industry standard; free tier |
| **Unreal Engine** 🟡 | Free; 5% royalty after $1M revenue | Most powerful; photorealistic |
| **GDevelop** 🟢 | Free, open-source | No-code game engine; web-based |
| **LÖVE (Love2D)** 🟢 | Fully free, open-source | Lua-based 2D game framework |
| **Pygame** 🟢 | Fully free, open-source | Python game development |
| **Phaser** 🟢 | Fully free, open-source | HTML5/JS game framework |
| **Three.js** 🟢 | Fully free, open-source | 3D graphics in the browser |
| **Babylon.js** 🟢 | Fully free, open-source | WebGL game/viz framework |
| **OpenGameArt** 🟢 | Free CC game assets | Sprites, music, sounds |
| **Kenney Assets** 🟢 | Free CC0 game assets | 40,000+ assets; public domain |
| **itch.io** 🟢 | Free to publish games | Indie game platform; 0% cut option |

### Motion Graphics & VFX
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **DaVinci Resolve** 🟢 | Full professional editor; free | Industry color grading |
| **Natron** 🟢 | Fully free, open-source | Nuke-like compositor |
| **Kdenlive** 🟢 | Fully free, open-source | Solid Linux/Mac/Win editor |
| **Shotcut** 🟢 | Fully free, open-source | Cross-platform video editor |
| **OpenShot** 🟢 | Fully free, open-source | Simple; beginner-friendly |
| **Olive** 🟢 | Fully free, open-source | Non-linear editor in dev |
| **VirtualDub2** 🟢 | Fully free, open-source | Windows video processing |
| **HandBrake** 🟢 | Fully free, open-source | Video transcoder |
| **FFmpeg** 🟢 | Fully free, open-source | The backbone of all video tools |
| **Lossless Cut** 🟢 | Fully free, open-source | Fast lossless video trimming |

### Typography & Font Tools
| Service | Free Tier | Notes |
|---|---|---|
| **FontForge** 🟢 | Fully free, open-source | Font editor; professional-grade |
| **Birdfont** 🟢 | Free, open-source | Font editor; simpler than FontForge |
| **Glyphr Studio** 🟢 | Free, browser-based | Web font editor |
| **FontBase** 🟢 | Free font manager | Organize + activate local fonts |
| **Typeface 3** 🔵 | Paid Mac app; reference | Best macOS font manager |

### Color Tools
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Coolors** 🟢 | Free palette generator | Fast; shareable |
| **Paletton** 🟢 | Fully free | Color scheme designer |
| **Adobe Color** 🟢 | Fully free | Color wheel + harmony rules |
| **Khroma** 🟢 | Free AI color tool | Personalized palettes |
| **Reasonable Colors** 🟢 | Free, open-source | Accessible color system |
| **ColorHunt** 🟢 | Free palette library | Curated palettes |
| **Happy Hues** 🟢 | Free | Palettes with real UI context |
| **Tailwind Colors** 🟢 | Fully free | Tailwind CSS color palette |

---

## 🎙️ Audio, Podcasting & Music Production

### Audio Editing & Recording
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Audacity** 🟢 | Fully free, open-source | The standard; multi-track |
| **Tenacity** 🟢 | Free, open-source Audacity fork | Privacy-respecting alternative |
| **Ardour** 🟢 | Free to compile; $1+ binary | Professional DAW; MIDI + audio |
| **LMMS** 🟢 | Fully free, open-source | Music production; beats + synths |
| **Reaper** 🔵 | 60-day free trial; $60 discount | Widely used; affordable |
| **GarageBand** 🟢 | Free for macOS/iOS | Apple's free DAW |
| **Cakewalk** 🟢 | Free for Windows (BandLab) | Full-featured Windows DAW |
| **Ocenaudio** 🟢 | Fully free | Simple cross-platform audio editor |
| **WavePad** 🟡 | Free basic version | Beginner-friendly |
| **Adobe Podcast Enhance** 🟢 | 1 hour/day free | AI noise removal; mic enhancement |

### Podcasting
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Anchor / Spotify for Podcasters** 🟢 | Fully free hosting + distribution | Most popular free podcast host |
| **Buzzsprout** 🟡 | 2 hrs/month; episodes deleted after 90 days | Easy distribution |
| **Podbean** 🟢 | 5 hrs/month free storage | Simple hosting |
| **Spreaker** 🟢 | 5 hrs storage free | Live podcast support |
| **Riverside.fm** 🟡 | 2 hrs recording/month free | Best quality remote recording |
| **Zencastr** 🟡 | 8 hrs recording/month free | Remote recording; local tracks |
| **Castopod** 🟢 | Self-hosted, open-source | ActivityPub-federated podcast host |
| **Whisper (OpenAI)** 🟢 | Open-source, self-hosted | Best free transcription model |
| **Whisper.cpp** 🟢 | Free, runs locally | Fast local transcription |

### AI Music Generation
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Suno** 🟡 | 50 credits/day free | AI song generation; vocals included |
| **Udio** 🟡 | Limited free credits | High-quality AI music |
| **AIVA** 🟢 | 3 downloads/month free | Cinematic / orchestral compositions |
| **Soundraw** 🟡 | Free preview; limited downloads | AI royalty-free music |
| **Beatoven.ai** 🟡 | Limited free minutes | Mood-based music generation |
| **Mubert** 🟢 | 25 tracks/month free | Stream-based AI music |

### Sound Libraries
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Freesound.org** 🟢 | CC-licensed sound FX; community | Largest free SFX library |
| **ZapSplat** 🟢 | 100,000+ free sounds | Attribution required on free |
| **BBC Sound Effects** 🟢 | 33,000+ free sounds | Personal/research use |
| **Mixkit** 🟢 | Free music + SFX; no attribution | Clean licensing |
| **ccMixter** 🟢 | CC-licensed music | Remix-friendly tracks |
| **Free Music Archive** 🟢 | CC-licensed albums | Curated high-quality music |
| **Incompetech** 🟢 | Free Kevin MacLeod music | CC attribution required |

---

## 📡 Media & Broadcasting

### Streaming
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **OBS Studio** 🟢 | Fully free, open-source | The standard for streaming/recording |
| **Streamlabs** 🟢 | Free (OBS-based) | Easier UI; built-in alerts |
| **Restream** 🟢 | Multistream to 2 platforms free | Simultaneous streaming |
| **Owncast** 🟢 | Self-hosted, open-source | Self-hosted Twitch alternative |
| **PeerTube** 🟢 | Self-hosted, open-source | Federated YouTube alternative |

### Video Hosting
| Service | Free Tier | Notes |
|---|---|---|
| **YouTube** 🟢 | Free unlimited hosting | The default; monetization possible |
| **Vimeo** 🟡 | 5 GB free storage | Better quality; limited free |
| **Cloudflare Stream** 🟡 | $5/1000 mins; free trial | Fast global video delivery |
| **Bunny Stream** 🟡 | Low cost per GB; no free forever | Cheap CDN-backed video |
| **Peertube** 🟢 | Self-hosted, open-source | Own your video platform |

### Screen Recording
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **OBS Studio** 🟢 | Fully free | Best quality recording |
| **Loom** 🟡 | 25 videos, 5 min each free | Share-first screen recorder |
| **Tella** 🟡 | Limited free tier | Beautiful async video |
| **Kap** 🟢 | Free, open-source (macOS) | Clean GIF/MP4 recorder |
| **ShareX** 🟢 | Free, open-source (Windows) | Screenshot + recording power tool |
| **Flameshot** 🟢 | Free, open-source (Linux/Mac/Win) | Screenshot + annotation |
| **Peek** 🟢 | Free, open-source (Linux) | GIF screen recorder |

---

## 🔬 Science, Research & Academia

### Research Discovery
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Google Scholar** 🟢 | Fully free | Citation search; widely used |
| **Semantic Scholar** 🟢 | Fully free; AI-powered | Citation graphs + AI summaries |
| **Perplexity AI** 🟢 | Free with citations | Best AI research assistant |
| **Elicit** 🟢 | Systematic review automation | Literature review tool |
| **Consensus** 🟢 | AI-powered research search | Finds scientific consensus |
| **Connected Papers** 🟢 | 5 graphs/month free | Visualize paper relationships |
| **ResearchRabbit** 🟢 | Fully free | Paper discovery + collections |
| **Litmaps** 🟡 | Free limited access | Citation-based discovery |
| **PubMed** 🟢 | Fully free | Biomedical literature |
| **arXiv** 🟢 | Fully free | Preprints: physics, CS, math, bio |
| **SSRN** 🟢 | Fully free | Social science preprints |
| **JSTOR** 🟡 | 6 free articles/month | Archival academic journals |
| **Unpaywall** 🟢 | Free browser extension | Find legal free PDF versions |
| **Sci-Hub** ⚠️ | Free; legal status varies by country | Use at your own risk |
| **Open Access Button** 🟢 | Fully free | Find legal open access papers |

### Notebooks & Data Science
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Jupyter** 🟢 | Fully free, open-source | The standard for data science |
| **Google Colab** 🟢 | Free GPU; T4; 12hr sessions | Hosted Jupyter with GPU |
| **Kaggle Kernels** 🟢 | 30 GPU hrs/week; datasets | Free GPU + competitions |
| **Google NotebookLM** 🟢 | 100 notebooks, 50 sources each | Upload docs; AI answers from them |
| **DeepNote** 🟢 | 750 compute hrs/month free | Collaborative notebooks |
| **Observable** 🟢 | Free for public notebooks | JavaScript-based data notebooks |
| **Marimo** 🟢 | Fully free, open-source | Reactive Python notebooks |
| **Streamlit** 🟢 | Free cloud deployment | Python data apps |
| **Gradio** 🟢 | Fully free, open-source | ML model demos |
| **Datasette** 🟢 | Fully free, open-source | Explore SQLite as a web API |

### Scientific Computing
| Service | Free Tier | Notes |
|---|---|---|
| **Python (NumPy, SciPy, Pandas)** 🟢 | Fully free, open-source | The standard scientific stack |
| **R + RStudio** 🟢 | Fully free, open-source | Statistics + data science |
| **GNU Octave** 🟢 | Fully free, open-source | MATLAB alternative |
| **SageMath** 🟢 | Fully free, open-source | Advanced math; algebra/calculus |
| **Maxima** 🟢 | Fully free, open-source | Computer algebra system |
| **Julia** 🟢 | Fully free, open-source | Fast scientific computing |
| **Scilab** 🟢 | Fully free, open-source | Numerical computation |
| **ROOT** 🟢 | Fully free (CERN) | Physics data analysis framework |
| **Wolfram Alpha** 🟡 | Free basic queries | Math + science computation |
| **GeoGebra** 🟢 | Fully free | Interactive math + geometry |
| **Desmos** 🟢 | Fully free | Online graphing calculator |
| **GNU Plot** 🟢 | Fully free, open-source | Command-line plotting |

### GIS & Mapping
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **QGIS** 🟢 | Fully free, open-source | Best free GIS; ArcGIS alternative |
| **GRASS GIS** 🟢 | Fully free, open-source | Raster/vector spatial analysis |
| **OpenStreetMap** 🟢 | Fully free, community-maintained | The free world map |
| **Leaflet.js** 🟢 | Fully free, open-source | Lightweight web mapping |
| **MapLibre GL** 🟢 | Fully free, open-source | Mapbox fork; no API key |
| **Mapnik** 🟢 | Fully free, open-source | Map rendering toolkit |
| **Nominatim** 🟢 | Free OSM geocoding | Geocoding via OpenStreetMap |
| **OpenRouteService** 🟢 | Free API; routing + isochrones | OSM-based routing |
| **Overpass API** 🟢 | Fully free | Query raw OSM data |
| **Felt** 🟡 | Free tier; collaborative maps | Modern GIS web app |
| **Kepler.gl** 🟢 | Fully free, open-source | Geospatial data visualization |
| **Deck.gl** 🟢 | Fully free, open-source | WebGL geospatial layers |
| **GDAL** 🟢 | Fully free, open-source | Geospatial data translator |

### Lab & Data Management
| Service | Free Tier | Notes |
|---|---|---|
| **Zenodo** 🟢 | Free research data/software hosting | CERN-backed; DOI assignment |
| **Figshare** 🟢 | Free data + figure sharing | Academic publishing |
| **OSF (Open Science Framework)** 🟢 | Fully free | Pre-registration + data sharing |
| **Dataverse** 🟢 | Self-hosted or Harvard instance | Research data repository |
| **OpenRefine** 🟢 | Fully free, open-source | Data cleaning + transformation |
| **sciNote** 🟢 | Free, open-source ELN | Electronic lab notebook |

---

## 📐 Diagramming & Visual Thinking

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **draw.io / diagrams.net** 🟢 | Fully free, open-source | Best free diagramming; VS Code plugin |
| **Excalidraw** 🟢 | Fully free, open-source | Hand-drawn style; collaborative |
| **tldraw** 🟢 | Fully free, open-source | Infinite canvas; embeddable |
| **Mermaid.js** 🟢 | Fully free, open-source | Diagrams as code |
| **PlantUML** 🟢 | Fully free, open-source | UML from text |
| **Structurizr** 🟡 | Free for 1 workspace | C4 architecture diagrams |
| **Kroki** 🟢 | Fully free, open-source | Unified diagram rendering API |
| **Lucidspark** 🟡 | 3 documents free | Whiteboard + diagrams |
| **Whimsical** 🟢 | 4 files free | Flowcharts + wireframes + mindmaps |
| **Miro** 🟢 | 3 boards free | Collaborative whiteboard |
| **FigJam** 🟡 | 3 files on Figma free plan | Collaborative whiteboarding |
| **Coggle** 🟢 | 3 private diagrams free | Mind mapping |
| **FreeMind** 🟢 | Fully free, open-source | Mind mapping desktop app |
| **XMind** 🟡 | Limited free | Mind mapping; popular |
| **Markmap** 🟢 | Fully free, open-source | Markdown to mind map |

---

## 🏥 Health, Wellness & Productivity Tools

### Personal Productivity
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Todoist** 🟢 | 5 projects, unlimited tasks free | Best task manager |
| **TickTick** 🟢 | Generous free tier | Tasks + habits + Pomodoro |
| **Microsoft To Do** 🟢 | Fully free | Simple; Wunderlist successor |
| **Tasks.org** 🟢 | Fully free, open-source Android | Open-source task manager |
| **Habitica** 🟢 | Fully free | Gamified habits + tasks |
| **Loop Habit Tracker** 🟢 | Free, open-source Android | Habit tracking |
| **Streaks** 🔵 | Paid iOS; reference | Best iOS habit tracker |
| **Notion** 🟢 | Unlimited pages; limited blocks | Docs + tasks + wikis |
| **Logseq** 🟢 | Fully free, open-source | Outliner + PKM |
| **Obsidian** 🟢 | Free for personal; local | Notes + tasks + graph |
| **StandardNotes** 🟢 | Free, end-to-end encrypted | Private note-taking |

### Time Tracking
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Toggl Track** 🟢 | Unlimited tracking, reports; up to 5 users | Best free time tracker |
| **Clockify** 🟢 | Unlimited time tracking; unlimited users | Generous free |
| **ActivityWatch** 🟢 | Fully free, open-source | Local-first automatic tracking |
| **Kimai** 🟢 | Self-hosted, open-source | Full-featured time tracking |
| **Wakatime** 🟢 | Free tier; coding time stats | Automatic dev time tracking |

### Focus & Pomodoro
| Service | Free Tier | Notes |
|---|---|---|
| **Pomofocus** 🟢 | Fully free, browser-based | Simple Pomodoro timer |
| **Forest** 🟡 | Free on desktop | Gamified focus |
| **Flocus** 🟢 | Free tier | Ambient focus tool |
| **Cold Turkey** 🟡 | Limited free | Website/app blocker |
| **LeechBlock** 🟢 | Free browser extension | Time-based site blocking |
| **uBlacklist** 🟢 | Free browser extension | Block sites from search results |

### Mental Health & Mindfulness
| Service | Free Tier | Notes |
|---|---|---|
| **Headspace** 🟡 | Limited free content | Meditation; mostly paid |
| **Insight Timer** 🟢 | 100,000+ free meditations | Largest free meditation library |
| **Medito** 🟢 | Fully free, open-source | Meditation app; no paywall |
| **Wim Hof App** 🟡 | Basic breathing free | Breathing + cold exposure |
| **Calm** 🟡 | Limited free content | Sleep + meditation |

---

## 🏗️ Architecture, Engineering & CAD

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **FreeCAD** 🟢 | Fully free, open-source | Parametric 3D CAD |
| **OpenSCAD** 🟢 | Fully free, open-source | Programmer's solid CAD |
| **LibreCAD** 🟢 | Fully free, open-source | 2D CAD; DXF-compatible |
| **BRL-CAD** 🟢 | Fully free, open-source | Solid modeling (US Army) |
| **Tinkercad** 🟢 | Free, browser-based | Beginner CAD; Autodesk |
| **Onshape** 🟡 | Free for public documents | Cloud CAD; full-featured |
| **KiCad** 🟢 | Fully free, open-source | PCB design; electronics |
| **Fritzing** 🟡 | Pay-what-you-want | Arduino prototyping diagrams |
| **CircuitJS** 🟢 | Fully free, browser-based | Electronic circuit simulator |
| **LTspice** 🟢 | Free (Analog Devices) | SPICE circuit simulation |
| **MATLAB (Student)** 🔵 | Often free via universities | Reference |
| **Scilab** 🟢 | Fully free, open-source | MATLAB alternative |
| **Sweet Home 3D** 🟢 | Fully free, open-source | Interior design + floor plans |

---

## 👨‍💼 Business & Entrepreneurship

### CRM & Sales
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **HubSpot CRM** 🟢 | Unlimited contacts, contacts, deals | Best free CRM; full-featured |
| **Zoho CRM** 🟢 | 3 users, basic features | Solid free tier |
| **Odoo CRM** 🟢 | Self-hosted, open-source | Full CRM + ERP |
| **SuiteCRM** 🟢 | Self-hosted, open-source | SugarCRM fork |
| **Monica** 🟢 | Self-hosted, open-source | Personal CRM |
| **Folk** 🟡 | Limited free | Modern lightweight CRM |

### Invoicing & Accounting
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Wave** 🟢 | Fully free invoicing + accounting | Best free small biz accounting |
| **Invoice Ninja** 🟢 | Self-hosted, open-source | Full invoicing + time tracking |
| **Crater** 🟢 | Self-hosted, open-source | Invoices + payments |
| **Firefly III** 🟢 | Self-hosted, open-source | Personal finance manager |
| **GnuCash** 🟢 | Fully free, open-source | Double-entry desktop accounting |
| **Hledger** 🟢 | Fully free, open-source | Plain text accounting |
| **Actual Budget** 🟢 | Self-hosted, open-source | Zero-based budgeting |
| **Kresus** 🟢 | Self-hosted, open-source | Bank data aggregation |

### Customer Support
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Crisp** 🟢 | 2 agents, live chat, basic inbox | Best free live chat |
| **Tawk.to** 🟢 | Fully free live chat | No message limits |
| **Chatwoot** 🟢 | Self-hosted, open-source | Omnichannel support |
| **Freshdesk** 🟢 | Unlimited agents, email support | Generous free helpdesk |
| **Zammad** 🟢 | Self-hosted, open-source | Full helpdesk |
| **HelpDesk** 🟡 | 14-day trial then paid | Reference |
| **Papercups** 🟢 | Self-hosted, open-source | Intercom alternative |

### HR & Team Tools
| Service | Free Tier | Notes |
|---|---|---|
| **OrangeHRM** 🟢 | Self-hosted, open-source | Full HR management |
| **IceHrm** 🟢 | Self-hosted, open-source | HR + leave + payroll |
| **Frappe HR** 🟢 | Self-hosted, open-source | Modern HRMS |
| **Slack** 🟡 | 90-day message history; limited | The default team chat |
| **Discord** 🟢 | Unlimited messages; free | Better than Slack for communities |
| **Zulip** 🟢 | Self-hosted, open-source | Async-first team chat |
| **Mattermost** 🟢 | Self-hosted, open-source | Full Slack alternative |

---

## 🔭 Astronomy & Space Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Stellarium** 🟢 | Fully free, open-source | Planetarium software |
| **Celestia** 🟢 | Fully free, open-source | 3D space exploration |
| **SpaceEngine** 🟡 | Free basic; paid advanced | Realistic universe simulator |
| **Cartes du Ciel** 🟢 | Fully free | Astronomy charting |
| **KStars** 🟢 | Fully free, open-source | Astronomy + telescope control |
| **NASA Eyes** 🟢 | Fully free (NASA) | Solar system exploration |
| **NASA Open APIs** 🟢 | Free API keys | APOD, Mars Rover, Exoplanets |
| **Heavens Above** 🟢 | Fully free | ISS/satellite pass predictor |

---

## 🌿 Biology & Chemistry Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **BioPython** 🟢 | Fully free, open-source | Bioinformatics toolkit |
| **NCBI BLAST** 🟢 | Fully free (NIH) | Sequence alignment search |
| **UniProt** 🟢 | Fully free | Protein sequence + function DB |
| **Ensembl** 🟢 | Fully free | Genome browser |
| **UCSC Genome Browser** 🟢 | Fully free | Human genome annotations |
| **PyMOL Community** 🟢 | Free open-source version | Molecular visualization |
| **Avogadro** 🟢 | Fully free, open-source | Molecule editor + visualizer |
| **RDKit** 🟢 | Fully free, open-source | Cheminformatics library |
| **Jmol** 🟢 | Fully free, open-source | 3D molecular viewer |
| **Galaxy** 🟢 | Free web-based bioinformatics | Genomics workflows |
| **Bioconductor** 🟢 | Fully free, open-source (R) | Genomic data analysis |

---

## 📚 Books, Reading & Knowledge

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Project Gutenberg** 🟢 | 70,000+ free ebooks | Public domain classics |
| **Standard Ebooks** 🟢 | Free, beautifully formatted | High-quality public domain ebooks |
| **Open Library** 🟢 | Free digital lending | Internet Archive book loans |
| **Z-Library** ⚠️ | Free; legal status varies | Large book/paper repository |
| **Library Genesis** ⚠️ | Free; legal status varies | Academic papers + books |
| **Google Books** 🟢 | Free previews + full public domain | Large book search |
| **Libby / OverDrive** 🟢 | Free with library card | Borrow ebooks from libraries |
| **Goodreads** 🟢 | Fully free | Book tracking + reviews |
| **StoryGraph** 🟢 | Fully free | Privacy-focused Goodreads alt |
| **Calibre** 🟢 | Fully free, open-source | Ebook library management |
| **Foliate** 🟢 | Fully free, open-source | Beautiful ebook reader (Linux) |
| **Readarr** 🟢 | Self-hosted, open-source | Ebook collection manager |
| **Kavita** 🟢 | Self-hosted, open-source | Reading server for books/manga |

---

## 🌐 Translation & Language Learning

### Translation
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **DeepL** 🟢 | 500k chars/month free API | Best translation quality |
| **LibreTranslate** 🟢 | Self-hosted, open-source | No limits when self-hosted |
| **Argos Translate** 🟢 | Fully free, open-source | Offline translation |
| **Google Translate** 🟢 | Free web/app; 500k API chars/month | Widest language coverage |
| **Lingva** 🟢 | Self-hosted, open-source | Google Translate frontend |

### Language Learning
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Duolingo** 🟢 | Fully free (with ads) | Best gamified language app |
| **Anki** 🟢 | Fully free, open-source | Spaced repetition flashcards |
| **Mochi** 🟢 | Free tier | Modern spaced repetition |
| **Language Transfer** 🟢 | Fully free audio courses | Deep grammar; no app needed |
| **Clozemaster** 🟢 | Generous free tier | Grammar in context |
| **HelloTalk** 🟢 | Free language exchange | Chat with native speakers |
| **Tandem** 🟡 | Free with limits | Language exchange partner app |
| **Linguee** 🟢 | Fully free | Translation in context |
| **Reverso Context** 🟢 | Fully free | Translation + conjugation |
| **Tatoeba** 🟢 | Fully free, open-source | Sentence pairs in 400+ languages |
| **Forvo** 🟢 | Free with limits | Native pronunciation recordings |
| **IPA Chart** 🟢 | Fully free | Interactive phonetics |

---

## 🗺️ Travel & Geography

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **OpenStreetMap** 🟢 | Fully free, open data | The free world map |
| **OsmAnd** 🟢 | Free, open-source (offline maps) | Best offline GPS navigation |
| **Organic Maps** 🟢 | Fully free, open-source | Privacy-first maps |
| **Maps.me** 🟢 | Offline maps; free | Detailed offline travel maps |
| **Komoot** 🟡 | Free single region; hiking/cycling | Outdoor route planning |
| **AllTrails** 🟡 | Free basic; trails discovery | Hiking trail database |
| **Rome2Rio** 🟢 | Fully free | Multi-modal route search |
| **Skyscanner** 🟢 | Fully free | Flight price comparison |
| **Google Flights** 🟢 | Fully free | Best flight search |
| **Flightradar24** 🟡 | Basic free tier | Live flight tracking |
| **MarineTraffic** 🟡 | Basic free tier | Ship tracking |
| **Windy** 🟢 | Fully free | Advanced weather + wind maps |
| **Ventusky** 🟢 | Fully free | Beautiful weather visualization |

---

## 🧠 Mind, Philosophy & Self-Development

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Wikiversity** 🟢 | Fully free | Open learning community |
| **Khan Academy** 🟢 | Fully free | Math, science, humanities |
| **Coursera** 🟡 | Audit most courses free | University courses |
| **edX** 🟡 | Audit most courses free | MIT/Harvard/Berkeley courses |
| **MIT OpenCourseWare** 🟢 | Fully free | Full MIT curriculum |
| **TED Talks** 🟢 | Fully free | Ideas worth spreading |
| **Lex Fridman Podcast** 🟢 | Fully free | Long-form intellectual interviews |
| **Huberman Lab** 🟢 | Fully free | Neuroscience + health |
| **Philosophize This!** 🟢 | Fully free podcast | History of philosophy |
| **In Our Time (BBC)** 🟢 | Fully free | Ideas, science, philosophy |

---

## 🎮 Gaming Tools (Free)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Steam** 🟢 | Free to install; 100s of free games | Largest PC gaming platform |
| **itch.io** 🟢 | Thousands of free indie games | Creator-friendly platform |
| **RetroArch** 🟢 | Fully free, open-source | Emulator frontend; all consoles |
| **MAME** 🟢 | Fully free, open-source | Arcade emulator |
| **ScummVM** 🟢 | Fully free, open-source | Classic adventure games |
| **DOSBox** 🟢 | Fully free, open-source | Run old DOS games |
| **Lutris** 🟢 | Fully free, open-source | Linux game manager |
| **Heroic Launcher** 🟢 | Fully free, open-source | Epic/GOG on Linux |
| **ProtonDB** 🟢 | Fully free community site | Steam on Linux compatibility |

---

## 🔧 Utilities & System Tools

### File Management
| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Files (Windows)** 🟢 | Free, open-source | Best Windows file manager |
| **Thunar** 🟢 | Free, open-source | Lightweight Linux file manager |
| **Nemo** 🟢 | Free, open-source | Full-featured Linux file manager |
| **Midnight Commander** 🟢 | Free, open-source | TUI dual-panel file manager |
| **lf** 🟢 | Free, open-source | Minimal TUI file manager |
| **yazi** 🟢 | Free, open-source | Fast TUI file manager (Rust) |
| **Ranger** 🟢 | Free, open-source | Vim-inspired TUI file manager |
| **Double Commander** 🟢 | Free, open-source | Total Commander-like; cross-platform |

### Compression & Archives
| Service | Free Tier | Notes |
|---|---|---|
| **7-Zip** 🟢 | Fully free, open-source | Best file compression; 7z/ZIP/RAR |
| **PeaZip** 🟢 | Fully free, open-source | Cross-platform; 200+ formats |
| **Zstd** 🟢 | Fully free, open-source | Facebook's fast compression |
| **Brotli** 🟢 | Fully free, open-source | Google's web compression |

### Disk & System
| Service | Free Tier | Notes |
|---|---|---|
| **CrystalDiskInfo** 🟢 | Free | HDD/SSD health monitoring (Win) |
| **GParted** 🟢 | Fully free, open-source | Partition manager |
| **Ventoy** 🟢 | Fully free, open-source | Multi-boot USB creator |
| **Etcher / Raspberry Pi Imager** 🟢 | Fully free | Flash OS images to USB/SD |
| **Clonezilla** 🟢 | Fully free, open-source | Disk cloning |
| **Timeshift** 🟢 | Fully free, open-source | System snapshot (Linux) |
| **Rclone** 🟢 | Fully free, open-source | Sync files to any cloud |
| **Syncthing** 🟢 | Fully free, open-source | P2P file sync; no server |
| **Cryptomator** 🟢 | Fully free, open-source | Client-side cloud encryption |
| **Veracrypt** 🟢 | Fully free, open-source | Disk/volume encryption |

### Screen & Display
| Service | Free Tier | Notes |
|---|---|---|
| **f.lux** 🟢 | Fully free | Blue light filter; eye strain |
| **Redshift** 🟢 | Fully free, open-source | f.lux alternative (Linux) |
| **AutoHotkey** 🟢 | Fully free, open-source | Macro + automation (Windows) |
| **PowerToys** 🟢 | Fully free (Microsoft) | Windows productivity utilities |
| **Rectangle** 🟢 | Fully free, open-source (macOS) | Window tiling manager |
| **AltTab** 🟢 | Fully free, open-source (macOS) | Better macOS app switcher |
| **Raycast** 🟢 | Free tier | Spotlight replacement (macOS) |
| **Albert** 🟢 | Fully free, open-source | Spotlight-like launcher (Linux) |
| **Rofi** 🟢 | Fully free, open-source | App launcher + switcher (Linux) |
| **KRunner** 🟢 | Built into KDE; free | Universal launcher |

---

## 🌐 Browser Extensions (Free, FOSS)

| Extension | Category | Notes |
|---|---|---|
| ⭐ **uBlock Origin** 🟢 | Ad blocker | The best; lightweight |
| **Privacy Badger** 🟢 | Tracker blocker | EFF-made |
| **Bitwarden** 🟢 | Password manager | Autofill from Bitwarden vault |
| **Vimium** 🟢 | Keyboard navigation | Vim keys in the browser |
| **Surfingkeys** 🟢 | Keyboard navigation | More configurable than Vimium |
| **darkreader** 🟢 | Dark mode | Dark mode for every website |
| **Bypass Paywalls** 🟢 | Paywall bypass | Open-source; unofficial |
| **Unpaywall** 🟢 | Research | Find free legal paper PDFs |
| **Web Scrobbler** 🟢 | Music | Last.fm/ListenBrainz scrobbler |
| **Tabliss** 🟢 | New tab | Beautiful customizable new tab |
| **Momentum** 🟡 | New tab | Daily focus + photos (limited free) |
| **Octotree** 🟢 | GitHub | Code tree for GitHub |
| **Refined GitHub** 🟢 | GitHub | GitHub UI improvements |
| **Tampermonkey** 🟢 | Scripting | Run userscripts on any site |
| **Violentmonkey** 🟢 | Scripting | Open-source Tampermonkey |
| **SponsorBlock** 🟢 | YouTube | Skip YouTube sponsor segments |
| **Return YouTube Dislikes** 🟢 | YouTube | Show dislike counts again |
| **DeArrow** 🟢 | YouTube | Replace clickbait thumbnails/titles |
| **I don't care about cookies** 🟢 | Privacy | Remove cookie banners |
| **ClearURLs** 🟢 | Privacy | Remove tracking parameters from URLs |

---

## 🤝 Community Collaboration & Open Source

| Resource | Type | Notes |
|---|---|---|
| ⭐ **GitHub / Codeberg** 🟢 | Code hosting | Contribute to open source |
| **Open Source Guides** 🟢 | Learning | GitHub's guide to open source |
| **First Contributions** 🟢 | Learning | Make your first PR |
| **Good First Issues** 🟢 | Discovery | Find beginner-friendly issues |
| **Up For Grabs** 🟢 | Discovery | Projects welcoming new contributors |
| **CodeTriage** 🟢 | Notifications | Get open issue emails for projects |
| **OpenCollective** 🟢 | Funding | Transparent project funding |
| **Liberapay** 🟢 | Funding | Recurring donations to creators |
| **Ko-fi** 🟢 | Funding | Support creators; 0% on donations |
| **GitHub Sponsors** 🟢 | Funding | Sponsor developers directly |

---

## 🎮 Game Development

### Engines & Frameworks

| Tool | Type | Notes |
|---|---|---|
| ⭐ **Godot Engine** 🟢 | 2D + 3D engine | Fully FOSS; MIT license; GDScript/C#/C++ |
| **Unity Personal** 🟢 | 3D/2D engine | Free below revenue cap; huge ecosystem |
| **Unreal Engine** 🟢 | AAA 3D engine | Free until $1M lifetime revenue; 3.5–5% royalty |
| **GDevelop** 🟢 | 2D no-code engine | Visual scripting; browser + desktop |
| **LÖVE (Love2D)** 🟢 | 2D Lua framework | Minimal; fast prototyping |
| **raylib** 🟢 | C game library | Simple; educational; no dependencies |
| **Pygame-CE** 🟢 | Python 2D library | Community edition; beginner-friendly |
| **SFML** 🟢 | C++ multimedia library | 2D games and apps |
| **SDL2** 🟢 | C cross-platform library | Low-level; all platforms |
| **Phaser** 🟢 | HTML5/JS 2D engine | Browser games; large community |
| **Bevy** 🟢 | Rust ECS game engine | Modern; data-driven; rapidly growing |
| **Defold** 🟢 | 2D engine | Free; Lua scripting; mobile-focused |
| **MonoGame** 🟢 | C# framework | XNA successor; cross-platform |
| **OpenRA** 🟢 | RTS engine | Real-time strategy; open remake engine |
| **TIC-80** 🟢 | Fantasy console | Tiny games in 240×136; all in one |
| **PICO-8** 🟡 | Fantasy console | $15 license; beloved indie tool |

### Game Assets & Tools

| Tool | Category | Notes |
|---|---|---|
| **Tiled Map Editor** 🟢 | Level editor | 2D tile maps; many engine integrations |
| **LDtk** 🟢 | Level editor | Modern 2D level designer |
| **Aseprite** 🟡 | Pixel art | $20 or compile from source free (FOSS) |
| **LibreSprite** 🟢 | Pixel art | Aseprite fork; fully free |
| **Piskel** 🟢 | Pixel art | Browser-based; no install |
| **PixiEditor** 🟢 | Pixel art | Windows; modern FOSS pixel editor |
| **Blender** 🟢 | 3D modeling/animation | Industry-grade; completely free |
| **MagicaVoxel** 🟢 | Voxel editor | Free; stunning voxel art |
| **Mixamo** 🟢 | 3D animation | Free character animations (Adobe) |
| **OpenGameArt.org** 🟢 | Asset library | Free CC-licensed game assets |
| **Kenney.nl** 🟢 | Asset library | 100k+ CC0 game assets |
| **itch.io (free assets)** 🟢 | Asset marketplace | Large collection of free assets |
| **BFXR / SFXR** 🟢 | Sound effects | Retro 8-bit SFX generators |
| **JSFXR** 🟢 | Sound effects | Browser-based 8-bit SFX |
| **Audacity** 🟢 | Audio editing | Record and edit game audio |

### Narrative & Interactive Fiction

| Tool | Category | Notes |
|---|---|---|
| ⭐ **Twine** 🟢 | Interactive fiction | Visual branching story tool; browser |
| **Ink / Inky** 🟢 | Narrative scripting | Inkle's open narrative language; Unity-friendly |
| **Ren'Py** 🟢 | Visual novel engine | Python; mobile + desktop |
| **Inform 7** 🟢 | Text adventure | Natural language game design |
| **Choicescript** 🟢 | Choice fiction | Used by Choice of Games; free to use |

---

## 🎵 Music Production & Audio

### DAWs (Digital Audio Workstations)

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **LMMS** 🟢 | Fully free, open-source | Electronic music; FL Studio-like; Win/Mac/Linux |
| **Ardour** 🟢 | FOSS; pay-what-you-want binary | Professional recording + mixing |
| **Waveform Free** 🟢 | Fully featured free DAW | Win/Mac/Linux/Raspberry Pi |
| **GarageBand** 🟢 | Free on Mac/iOS | Apple; beginner-friendly |
| **Cakewalk by BandLab** 🟢 | Windows only; fully free | Former $600 DAW now free |
| **Reaper** 🔵 | $60 but unlimited trial | Near-free; $60 discounted license |
| **Tracktion T7** 🟢 | Older version free | Solid DAW; free T7 version |
| **LUNA** 🟢 | Free for UA interface owners | Mac; recording-focused |

### Audio Editors & Tools

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Audacity** 🟢 | Fully free, open-source | The standard audio editor; every platform |
| **Ocenaudio** 🟢 | Free; cross-platform | Clean modern audio editor |
| **Tenacity** 🟢 | Audacity fork; fully FOSS | Privacy-respecting Audacity alternative |
| **WaveShop** 🟢 | Free; Windows | Bit-perfect audio editor |
| **Sonic Visualiser** 🟢 | Fully free, open-source | Audio analysis + visualization |
| **Spek** 🟢 | Fully free, open-source | Spectrum analyzer |

### Free VST Plugins & Instruments

| Tool | Category | Notes |
|---|---|---|
| ⭐ **Komplete Start** 🟢 | Instruments + effects | Native Instruments; huge free bundle |
| **MeldaProduction MFreeEffectsBundle** 🟢 | 40+ free effects | EQ, compressor, reverb, delay, more |
| **Kilohearts Essentials** 🟢 | 32 free effect plugins | High-quality; no time limits |
| **Vital** 🟢 | Spectral wavetable synth | Free version; stunning sound |
| **OB-Xd** 🟢 | Oberheim synth emulation | Classic analog sound; FOSS |
| **Surge XT** 🟢 | Synthesizer; fully FOSS | Huge; professional-grade |
| **ZynAddSubFX / ZAMPlugins** 🟢 | Synth + effects | FOSS; ships with LMMS |
| **Voxengo SPAN** 🟢 | Spectrum analyzer | Industry-standard free analyzer |
| **Youlean Loudness Meter** 🟢 | Mastering tool | LUFS metering; free version |
| **JACK Audio** 🟢 | Audio routing | Professional Linux audio routing |
| **VCV Rack** 🟢 | Modular synthesizer | Virtual Eurorack; free + paid modules |

### Music Notation

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **MuseScore** 🟢 | Fully free, open-source | Professional notation; Win/Mac/Linux |
| **LilyPond** 🟢 | Fully free, open-source | Engraving-quality notation from text |
| **Frescobaldi** 🟢 | LilyPond frontend; FOSS | GUI for LilyPond |
| **LMMS Piano Roll** 🟢 | Bundled in LMMS | Basic MIDI notation |

---

## ✍️ Writing & Publishing

### Writing Software

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Obsidian** 🟢 | Free for personal use | Markdown notes + graph; local-first |
| **Logseq** 🟢 | Fully free, open-source | Outliner; PKM; local Markdown |
| **Joplin** 🟢 | Fully free, open-source | Notes + notebooks; E2E encryption |
| **Standard Notes** 🟢 | Free; E2E encrypted | Minimalist; privacy-first |
| **Focuswriter** 🟢 | Fully free, open-source | Distraction-free writing |
| **Write! App** 🟡 | Free tier | Distraction-free; cloud sync on paid |
| **ghostwriter** 🟢 | Fully free, open-source | Markdown editor; KDE |
| **Typora** 🟡 | $15 one-time | Best Markdown editor (worth knowing) |
| **Mark Text** 🟢 | Fully free, open-source | Real-time Markdown preview |
| **Zettlr** 🟢 | Fully free, open-source | Academic writing + Zettelkasten |

### Long-Form / Fiction Writing

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Manuskript** 🟢 | Fully free, open-source | Novel writing; outliner + chapters |
| **novelWriter** 🟢 | Fully free, open-source | Minimalist novel writing tool |
| **bibisco** 🟢 | Community edition free | Character-first novel writing |
| **Plume Creator** 🟢 | Fully free, open-source | Scene-based novel writing |
| **Scrivener** 🔵 | 30-day trial | $49 one-time; industry standard |
| **WriterDuet** 🟡 | 3 scripts free | Screenplay collaboration |
| **Highland 2** 🟡 | Free tier | Mac screenplay writer |
| **Fountain** 🟢 | Free open format | Plain text screenplay format |
| **Trelby** 🟢 | Fully free, open-source | Screenwriting; Windows + Linux |

### Academic & Technical Writing

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **LaTeX (TeX Live / MiKTeX)** 🟢 | Fully free | Academic publishing gold standard |
| **Overleaf** 🟡 | 1 collaborator free | Online LaTeX editor; widely used |
| **Zotero** 🟢 | Free; 300 MB cloud storage | Reference manager; open-source |
| **Mendeley** 🟢 | 2 GB free | Reference manager; Elsevier |
| **Pandoc** 🟢 | Fully free, open-source | Universal document converter |
| **draw.io / diagrams.net** 🟢 | Fully free, open-source | Diagrams for papers and docs |

### Grammar & Editing

| Tool | Free Tier | Notes |
|---|---|---|
| **Grammarly** 🟡 | Free grammar + basic suggestions | Premium unlocks more; browser ext |
| **LanguageTool** 🟢 | Free; open-source self-hostable | Multi-language grammar checker |
| **Hemingway Editor** 🟢 | Free web version | Readability + sentence simplification |
| **ProWritingAid** 🟡 | Free with limits | Deep style analysis |
| **Vale** 🟢 | Fully free, open-source | CLI prose linter for devs |

### Publishing Platforms (Free Tiers)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Substack** 🟢 | Free until monetization | Newsletter + posts; 10% cut on paid |
| **Beehiiv** 🟢 | Up to 2,500 subscribers free | Best newsletter platform free tier |
| **Ghost** 🟢 | Self-hosted free | Newsletter + blog + membership |
| **Medium** 🟢 | Free to publish | Built-in audience; Partner Program |
| **dev.to** 🟢 | Fully free | Developer blogging community |
| **Hashnode** 🟢 | Free; custom domain | Dev blogging; headless option |
| **Write.as** 🟡 | Free with limits | Minimal, anonymous blogging |

---

## 🎨 3D, Animation & VFX

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Blender** 🟢 | Fully free, open-source | 3D modeling, sculpting, rigging, animation, VFX, compositing, rendering, Grease Pencil 2D |
| **FreeCAD** 🟢 | Fully free, open-source | Parametric 3D CAD; engineering |
| **OpenSCAD** 🟢 | Fully free, open-source | Code-based 3D modeling; great for 3D printing |
| **OpenShot** 🟢 | Fully free, open-source | Video + basic VFX; beginner-friendly |
| **Natron** 🟢 | Fully free, open-source | Node-based compositing (Nuke alternative) |
| **DaVinci Resolve** 🟢 | Full free version | Professional color grading + editing + Fusion VFX |
| **Synfig Studio** 🟢 | Fully free, open-source | 2D vector animation |
| **OpenToonz** 🟢 | Fully free, open-source | Professional 2D animation (used by Studio Ghibli) |
| **Pencil2D** 🟢 | Fully free, open-source | Simple 2D hand-drawn animation |
| **Rive** 🟢 | Free for 3 files | Interactive vector animations for web/apps |
| **Cavalry** 🟡 | Free tier | Motion design; procedural 2D |
| **Cascadeur** 🟡 | Free indie tier | AI-assisted 3D character animation |
| **Wings3D** 🟢 | Fully free, open-source | Subdivision surface 3D modeler |
| **MeshLab** 🟢 | Fully free, open-source | 3D mesh processing + cleaning |
| **Dust3D** 🟢 | Fully free, open-source | Quick 3D character modeling |
| **MagicaVoxel** 🟢 | Fully free | Voxel art + renderer |
| **Daz 3D** 🟢 | Free software + base assets | 3D character creation; content store model |

---

## 🗺️ GIS & Mapping

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **QGIS** 🟢 | Fully free, open-source | The standard FOSS GIS desktop app |
| **GRASS GIS** 🟢 | Fully free, open-source | Advanced geospatial analysis |
| **OpenLayers** 🟢 | Fully free, open-source | Web mapping library |
| **Leaflet.js** 🟢 | Fully free, open-source | Lightweight web maps |
| **MapLibre GL JS** 🟢 | Fully free, open-source | Vector tile rendering; Mapbox GL fork |
| **GeoServer** 🟢 | Fully free, open-source | OGC-compliant map server |
| **PostGIS** 🟢 | Fully free, open-source | Spatial database extension for PostgreSQL |
| **OpenStreetMap** 🟢 | Free map data; CC-BY-SA | The Wikipedia of maps |
| **Overpass Turbo** 🟢 | Free OSM data query tool | Query OSM in the browser |
| **JOSM** 🟢 | Fully free | Advanced OSM editor |
| **uMap** 🟢 | Free hosted at umap.openstreetmap.fr | Custom maps on OSM |
| **Felt** 🟡 | Free tier | Modern collaborative mapping |
| **Maptiler Cloud** 🟡 | 100k tiles/month free | OSM-based hosted map tiles |

---

## 🔬 Science & Research

### Mathematics

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **SageMath** 🟢 | Fully free, open-source | Python-based; Mathematica alternative |
| **GNU Octave** 🟢 | Fully free, open-source | MATLAB-compatible numerical computing |
| **Maxima** 🟢 | Fully free, open-source | Computer algebra system (CAS) |
| **R** 🟢 | Fully free, open-source | Statistics gold standard |
| **RStudio / Posit** 🟢 | Free open-source edition | R IDE; best for data science in R |
| **Julia** 🟢 | Fully free, open-source | High-performance scientific computing |
| **Scilab** 🟢 | Fully free, open-source | MATLAB alternative; signal processing |
| **GeoGebra** 🟢 | Free web + desktop | Interactive geometry, algebra, calculus |
| **Desmos** 🟢 | Free web + app | Beautiful graphing calculator |
| **WolframAlpha** 🟡 | Free basic queries | Computational knowledge engine |
| **GNUplot** 🟢 | Fully free, open-source | Command-line plotting |
| **Matplotlib** 🟢 | Fully free, open-source | Python plotting standard |

### Physics & Engineering

| Tool | Free Tier | Notes |
|---|---|---|
| **OpenFOAM** 🟢 | Fully free, open-source | CFD (computational fluid dynamics) |
| **Elmer FEM** 🟢 | Fully free, open-source | Finite element simulation |
| **FreeCAD** 🟢 | Fully free, open-source | Parametric CAD + FEM simulation |
| **KiCad** 🟢 | Fully free, open-source | PCB/circuit design; CERN-backed |
| **ngspice** 🟢 | Fully free, open-source | SPICE circuit simulator |
| **LTspice** 🟢 | Free (Analog Devices) | SPICE simulator; widely used |
| **Fritzing** 🟡 | Small donation expected | Arduino/electronics design tool |
| **OpenModelica** 🟢 | Fully free, open-source | Multi-physics system simulation |
| **Scilab/Xcos** 🟢 | Fully free | MATLAB/Simulink alternative |

### Chemistry & Biology

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Avogadro** 🟢 | Fully free, open-source | Molecular editor + visualizer |
| **PyMOL (open-source)** 🟢 | Free open-source build | Molecular visualization |
| **VMD** 🟢 | Free for academic | Molecular dynamics visualization |
| **GROMACS** 🟢 | Fully free, open-source | Molecular dynamics simulation |
| **BLAST (NCBI)** 🟢 | Free web + local | Sequence alignment tool |
| **BioPython** 🟢 | Fully free, open-source | Biological computation in Python |
| **Galaxy** 🟢 | Free web platform | Bioinformatics workflows |
| **Chimera / ChimeraX** 🟢 | Free for non-commercial | Protein structure visualization |
| **RDKit** 🟢 | Fully free, open-source | Cheminformatics toolkit |

### Astronomy

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Stellarium** 🟢 | Fully free, open-source | Planetarium; web + desktop |
| **Celestia** 🟢 | Fully free, open-source | Real-time space simulation |
| **KStars** 🟢 | Fully free, open-source | KDE planetarium + INDI support |
| **Ekos / INDI** 🟢 | Fully free | Astrophotography control platform |
| **ASTAP** 🟢 | Fully free | Astrometric solver + FITS viewer |
| **DeepSkyStacker** 🟢 | Fully free; Windows | Astrophotography image stacking |
| **Siril** 🟢 | Fully free, open-source | Astrophoto processing; Linux/Mac/Win |
| **NASA Worldwind** 🟢 | Fully free, open-source | 3D interactive globe |

### Data Science & Statistics

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Jupyter Notebook / JupyterLab** 🟢 | Fully free, open-source | The standard data science environment |
| **Python (NumPy/Pandas/Scikit-learn)** 🟢 | Fully free, open-source | The complete free data science stack |
| **R + tidyverse** 🟢 | Fully free, open-source | Statistics + visualization |
| **Google Colab** 🟢 | Free GPU (T4) with limits | Hosted Jupyter; no setup |
| **Kaggle Notebooks** 🟢 | 30 GPU hrs/week free | Competition + notebook platform |
| **DuckDB** 🟢 | Fully free, open-source | In-process SQL for analytics |
| **Metabase** 🟢 | Self-hosted, open-source | BI dashboards from any database |
| **Apache Superset** 🟢 | Fully free, open-source | BI and data visualization |
| **Grafana** 🟢 | Fully free, open-source + cloud tier | Metrics + logs + dashboards |
| **Orange** 🟢 | Fully free, open-source | Visual data mining + ML |
| **Weka** 🟢 | Fully free, open-source | ML workbench; Java |
| **KNIME** 🟢 | Free community edition | Visual data pipelines |
| **RapidMiner** 🟡 | Free tier; 10k rows | Visual ML platform |

---

## 🌐 Social Media & Content Marketing

### Scheduling & Publishing

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Buffer** 🟢 | 3 channels, 10 posts/channel queued | Clean; browser extension; AI captions |
| **Metricool** 🟢 | 1 brand, 50 posts/month, 8 networks | Best free analytics + scheduling combo |
| **Later** 🟢 | 30 posts/month, 1 profile/platform | Best for Instagram visual planning |
| **Zoho Social** 🟢 | 1 brand, unlimited posts, 5 platforms | Unlimited posting on free; clean UI |
| **Pallyy** 🟢 | 15 scheduled posts/month; transparent | No hidden limits; good calendar view |
| **Postiz** 🟢 | Open-source; self-hostable | Social scheduling you can self-host |
| **Publer** 🟢 | 3 accounts, 10 scheduled posts | Multi-platform; AI assistant |
| **Hypefury** 🟡 | 7-day trial | Twitter/X growth tool |
| **TweetDeck / X Pro** 🟢 | Free basic version | Multi-column X/Twitter dashboard |

### Content Creation Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Canva** 🟢 | 250k+ templates, unlimited designs | Best for quick social content |
| **Adobe Express** 🟢 | Free with basic templates | Adobe; good free tier |
| **CapCut** 🟢 | Full-featured free video editor | Best for Reels/TikTok |
| **Clipchamp** 🟢 | Free; built into Windows 11 | Basic video editing in browser |
| **Lumen5** 🟡 | Free watermarked videos | Text-to-video for social |
| **Pika Labs** 🟡 | Free credits | AI video generation |
| **Descript** 🟡 | 1 hr transcription free | Video editing by transcript |

### Analytics & Monitoring

| Service | Free Tier | Notes |
|---|---|---|
| **Metricool** 🟢 | 3 months analytics free | Cross-platform analytics |
| **Social Blade** 🟢 | Free basic stats | YouTube/Twitch/TikTok analytics |
| **TweetBinder** 🟡 | Limited free hashtag tracking | Twitter analytics |
| **Brand24** 🔵 | 14-day trial | Social listening + mentions |
| **Mention** 🟡 | 250 mentions/month free | Brand monitoring |

---

## 🈳 Language Learning & Translation

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Duolingo** 🟢 | Fully free (ad-supported) | 40+ languages; gamified; best app |
| **Anki** 🟢 | Fully free, open-source | Spaced repetition flashcards |
| **Clozemaster** 🟡 | Free basic | Mass sentence practice |
| **Lingvist** 🟡 | Free trial; limited | AI-powered vocabulary |
| **Language Reactor** 🟢 | Free browser extension | Learn from Netflix/YouTube subtitles |
| **HelloTalk** 🟡 | Free basic language exchange | Chat with native speakers |
| **Tandem** 🟡 | Free basic | Language exchange partner app |
| **italki** 🔵 | Pay per lesson; no subscription | Affordable tutor marketplace |
| **Pimsleur** 🔵 | 7-day free trial | Audio-based; commute learning |
| **DeepL Translate** 🟢 | 500k chars/month free | Best neural translation |
| **LibreTranslate** 🟢 | FOSS; self-hostable | Open-source DeepL alternative |
| **Argos Translate** 🟢 | Fully free, offline, open-source | Local neural translation |

---

## ♿ Accessibility Tools

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **NVDA** 🟢 | Fully free, open-source | Best free Windows screen reader |
| **Orca Screen Reader** 🟢 | Fully free, open-source | Linux/GNOME screen reader |
| **axe DevTools** 🟢 | Free browser extension | Accessibility testing for devs |
| **WAVE** 🟢 | Free web tool + extension | Web accessibility evaluator |
| **Lighthouse** 🟢 | Built into Chrome DevTools | Accessibility + performance audits |
| **Color Oracle** 🟢 | Fully free | Color blindness simulator |
| **Colour Contrast Analyser** 🟢 | Fully free | WCAG contrast ratio checker |
| **AccessibilityInsights** 🟢 | Free (Microsoft) | Desktop + web accessibility testing |

---

## 📐 CAD & Engineering Design

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **FreeCAD** 🟢 | Fully free, open-source | Parametric 3D CAD; BIM support |
| **OpenSCAD** 🟢 | Fully free, open-source | Code-based solid modeling |
| **LibreCAD** 🟢 | Fully free, open-source | 2D CAD; DXF support |
| **BRL-CAD** 🟢 | Fully free, open-source | US Army origin; solid geometry |
| **Onshape** 🟡 | Free for public documents | Cloud-native CAD; professional |
| **Fusion 360** 🟡 | Free for personal use | Autodesk; full-featured |
| **KiCad** 🟢 | Fully free, open-source | PCB design; CERN-supported |
| **gEDA** 🟢 | Fully free, open-source | Electronics design suite |
| **Solvespace** 🟢 | Fully free, open-source | Parametric 2D/3D CAD; tiny binary |
| **Sweet Home 3D** 🟢 | Fully free, open-source | Interior design + floor planning |
| **SketchUp Free** 🟡 | Web-based free tier | 3D modeling; architecture |

---

## 🏥 Health & Wellness Tech

| Tool | Free Tier | Notes |
|---|---|---|
| **OpenMRS** 🟢 | Fully free, open-source | Medical record system (EMR) |
| **GNU Health** 🟢 | Fully free, open-source | Hospital management; FOSS |
| **OpenEMR** 🟢 | Fully free, open-source | Complete EHR system |
| **MyFitnessPal** 🟡 | Free food + exercise logging | Largest food database |
| **Cronometer** 🟡 | Free macro + nutrient tracking | More detailed than MFP |
| **Habitica** 🟢 | Free gamified habit tracker | RPG-style habits + tasks |
| **Medisafe** 🟢 | Free medication reminder app | Pill tracking + refill reminders |
| **OpenWearables** 🟢 | FOSS wearable platform | Open health data stack |
| **Nightscout** 🟢 | Fully free, open-source | Continuous glucose monitor data sharing |

---

## 🎒 Student & Education Tools

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Anki** 🟢 | Fully free, open-source | Spaced repetition; best study tool |
| **Quizlet** 🟡 | Free basic flashcards | Millions of user sets |
| **Notion** 🟢 | Free with education email | Best student workspace |
| **Google Workspace Edu** 🟢 | Free for schools | Docs, Sheets, Meet, Classroom |
| **Khan Academy** 🟢 | Fully free | Math, science, history, CS |
| **Wolfram Alpha** 🟡 | Free basic; step-by-step paid | Math + science answers |
| **Photomath** 🟢 | Free basic | Camera math solver |
| **Desmos** 🟢 | Fully free | Graphing calculator + activities |
| **Zotero** 🟢 | Free; 300 MB storage | Research reference manager |
| **Connected Papers** 🟢 | 5 graphs/month free | Visual academic paper explorer |
| **Semantic Scholar** 🟢 | Fully free | AI-powered research tool |
| **Unpaywall** 🟢 | Free browser extension | Find free legal PDFs of papers |
| **Open Library (Internet Archive)** 🟢 | Millions of free ebooks | Borrow + read online |
| **Project Gutenberg** 🟢 | 70k+ free ebooks | Public domain classics |
| **Librivox** 🟢 | Free public domain audiobooks | Volunteer-read audiobooks |

---

## 🧘 Personal Productivity & Life

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Todoist** 🟢 | 5 projects, 5 collaborators | Clean; cross-platform |
| **TickTick** 🟢 | Basic task management free | Calendar + habits + pomodoro |
| **Any.do** 🟢 | Basic tasks + daily planner | Clean UI; voice input |
| **Habitica** 🟢 | Fully free; gamified | RPG habit + task tracker |
| **Loop Habit Tracker** 🟢 | Fully free, open-source | Android; minimal; FOSS |
| **Streaks (iOS)** 🟡 | $4.99 one-time | Apple design award; 12 habits |
| **Toggl Track** 🟢 | Unlimited time tracking free | Best free time tracker |
| **Clockify** 🟢 | Unlimited free | Team time tracking |
| **Notion** 🟢 | Generous free tier | All-in-one workspace |
| **Obsidian** 🟢 | Free personal use | Knowledge + notes |
| **Logseq** 🟢 | Fully free, open-source | Daily journaling + PKM |
| **Standard Notes** 🟢 | Encrypted notes; free | Long-term free tier commitment |
| **Day One** 🟡 | Free basic journaling | Journaling; Mac/iOS |
| **Diarium** 🟡 | Affordable one-time | Windows journaling app |
| **Cal.com** 🟢 | Open-source scheduling | Calendly alternative; self-hostable |
| **Calendly** 🟡 | 1 event type free | Scheduling links |

---

## 🎥 Video & Streaming (Creation)

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **OBS Studio** 🟢 | Fully free, open-source | The standard for streaming + recording |
| **DaVinci Resolve** 🟢 | Full professional version free | Best free video editor; no watermark |
| **Kdenlive** 🟢 | Fully free, open-source | Linux-native; solid editing |
| **Shotcut** 🟢 | Fully free, open-source | Portable; broad format support |
| **OpenShot** 🟢 | Fully free, open-source | Beginner-friendly |
| **Olive Video Editor** 🟢 | Fully free, open-source | Node-based compositing |
| **HandBrake** 🟢 | Fully free, open-source | Video transcoding |
| **FFmpeg** 🟢 | Fully free, open-source | The universal video CLI tool |
| **Lossless Cut** 🟢 | Fully free, open-source | Fast lossless video trimming |
| **Peek** 🟢 | Fully free, open-source | GIF/WebM screen recorder (Linux) |
| **Gyroflow** 🟢 | Fully free, open-source | Video stabilization |
| **CapCut** 🟢 | Free desktop + mobile | Best quick social video editor |
| **Clipchamp** 🟢 | Free; built into Windows | Microsoft's browser video editor |
| **Canva Video** 🟢 | Free with watermark removed | Quick branded video |

### Streaming Platforms (Upload Free)

| Service | Free Tier | Notes |
|---|---|---|
| **YouTube** 🟢 | Unlimited uploads; monetizable | The default; 2B+ users |
| **PeerTube** 🟢 | Self-hostable; federated | Decentralized YouTube alternative |
| **Odysee / LBRY** 🟢 | Free to publish | Blockchain-backed; censorship-resistant |
| **Dailymotion** 🟢 | Free to publish | Alternative video hosting |
| **Rumble** 🟢 | Free to publish | Creator-friendly monetization |
| **Twitch** 🟢 | Free to stream | Gaming + creative streaming |
| **Kick.com** 🟢 | Free to stream; 95% revenue share | Twitch alternative; creator-friendly |

---

## 📰 News, RSS & Information

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **FreshRSS** 🟢 | Self-hosted, fully free | Best FOSS RSS aggregator |
| **Miniflux** 🟢 | Self-hosted, open-source | Minimal RSS reader |
| **Feedly** 🟡 | 3 feeds, 100 articles/month | Popular; limited free |
| **Inoreader** 🟡 | 150 sources, 300 articles free | Better free tier than Feedly |
| **NewsBlur** 🟢 | 64 free sites | Open-source; self-hostable |
| **Raven Reader** 🟢 | Fully free, open-source | Desktop RSS client |
| **Thunderbird** 🟢 | Fully free, open-source | Email + RSS reader combined |
| **NetNewsWire** 🟢 | Fully free, open-source | Mac/iOS RSS reader |
| **Wallabag** 🟢 | Self-hosted, open-source | Save articles for later |

---

## 🖨️ 3D Printing & Making

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Cura** 🟢 | Fully free, open-source | Best 3D printing slicer; Ultimaker |
| **PrusaSlicer** 🟢 | Fully free, open-source | Excellent slicer; Prusa-backed |
| **OrcaSlicer** 🟢 | Fully free, open-source | Bambu-compatible; popular fork |
| **OpenSCAD** 🟢 | Fully free, open-source | Code-based parametric models |
| **Tinkercad** 🟢 | Fully free (Autodesk) | Browser-based; beginner CAD |
| **Meshmixer** 🟢 | Fully free (Autodesk) | 3D mesh editing for printing |
| **Repetier-Host** 🟢 | Fully free | 3D printer control software |
| **OctoPrint** 🟢 | Fully free, open-source | Raspberry Pi printer server |
| **KiCAD** 🟢 | Fully free | PCB for makers + electronics |
| **Fritzing** 🟡 | Small fee requested | Breadboard + PCB design for makers |

---

## 🧩 Browser Extensions (Free)

| Extension | Category | Notes |
|---|---|---|
| ⭐ **uBlock Origin** 🟢 | Ad blocking | The best; efficient; open-source |
| **Privacy Badger (EFF)** 🟢 | Tracker blocking | Auto-learns trackers |
| **Bitwarden** 🟢 | Password manager | Browser vault; free |
| **Dark Reader** 🟢 | Dark mode | Dark mode for any website |
| **Vimium** 🟢 | Keyboard navigation | Vim-style browser control |
| **Unhook** 🟢 | Distraction blocking | Hide YouTube recommendations |
| **SponsorBlock** 🟢 | Skip YouTube sponsors | Crowdsourced skip points |
| **Return YouTube Dislike** 🟢 | YouTube fix | Restore dislike counts |
| **Tabliss** 🟢 | New tab page | Beautiful customizable new tab |
| **Momentum** 🟡 | New tab productivity | To-do + focus on new tab |
| **OneTab** 🟢 | Tab manager | Save all tabs as a list |
| **The Great Suspender (FOSS)** 🟢 | Memory saving | Suspend inactive tabs |
| **Refined GitHub** 🟢 | GitHub enhancement | Dozens of GitHub UI improvements |
| **OctoLinker** 🟢 | GitHub linking | Navigate code imports on GitHub |
| **Wappalyzer** 🟢 | Tech detector | Detect site tech stack |
| **ColorZilla** 🟢 | Color picker | Eyedropper from any page |
| **WhatFont** 🟢 | Font inspector | Identify fonts on any page |
| **Grammarly** 🟡 | Writing assistant | Grammar on any text box |
| **LanguageTool** 🟢 | Grammar + style | Open-source grammar extension |
| **Bypasser / Archive.ph** 🟢 | Paywall bypass | Read archived articles |

---

## 🌐 Web Archiving & Digital Preservation

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Wayback Machine** 🟢 | Fully free | Archive.org; save + browse web history |
| **Archive.ph** 🟢 | Fully free | Instant page archiving |
| **Zotero** 🟢 | Free; open-source | Save + cite web sources |
| **HTTrack** 🟢 | Fully free, open-source | Download entire websites |
| **Wget** 🟢 | Fully free, pre-installed | CLI website downloader |
| **Archivy** 🟢 | Self-hosted, open-source | Personal knowledge archive |

---

## 🔈 Podcasting

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Audacity** 🟢 | Fully free | Record + edit podcast audio |
| **Anchor / Spotify for Podcasters** 🟢 | Free hosting + distribution | Distribute to all platforms free |
| **Buzzsprout** 🟡 | 2 hrs/month, 90 days hosted | Easy podcast hosting |
| **Podbean** 🟡 | 5 hrs/month, 100 GB bandwidth | Podcast hosting + player |
| **Riverside.fm** 🟡 | 2 hrs/month free recording | Studio-quality remote recording |
| **Zencastr** 🟡 | 2 guests, 8 hrs/month free | Remote podcast recording |
| **Descript** 🟡 | 1 hr transcription free | Edit podcast like a document |
| **Headliner** 🟡 | 5 video clips/month free | Audiogram + promo clip creation |

---

## ☁️ File Sync & Cloud Storage

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Syncthing** 🟢 | Fully free, open-source | P2P sync; no server; private |
| **Nextcloud** 🟢 | Self-hosted, open-source | Full Google Drive/Office replacement |
| **Seafile** 🟢 | Self-hosted, open-source | Fast sync; client-side encryption |
| **Google Drive** 🟢 | 15 GB free | The standard; integrated with Docs |
| **OneDrive** 🟢 | 5 GB free | Windows-integrated |
| **iCloud** 🟢 | 5 GB free | Apple ecosystem |
| **MEGA** 🟢 | 20 GB free | E2E encrypted; generous |
| **pCloud** 🟡 | 10 GB free | Lifetime plan available |
| **Internxt** 🟢 | 10 GB free | Privacy-first; E2E encrypted |
| **Filen** 🟢 | 10 GB free | E2E encrypted; open-source |
| **Proton Drive** 🟢 | 1 GB free | Swiss-law; E2E encrypted |

---

## 🛠️ Package Managers & Dev Environment

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Homebrew** 🟢 | Fully free, open-source | macOS/Linux package manager |
| **nix / NixOS** 🟢 | Fully free, open-source | Reproducible; declarative config |
| **mise** 🟢 | Fully free, open-source | Runtime version manager (asdf successor) |
| **devenv** 🟢 | Fully free, open-source | Dev environments with Nix |
| **Devbox** 🟢 | Fully free, open-source | Nix-based portable dev shells |
| **Docker Desktop** 🟢 | Free for personal use | Container runtime + GUI |
| **Podman** 🟢 | Fully free, open-source | Daemonless Docker alternative |
| **Lima** 🟢 | Fully free, open-source | Linux VMs on macOS |
| **Colima** 🟢 | Fully free, open-source | Container runtime for macOS |

---

## 🤝 Collaboration & Remote Work

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Jitsi Meet** 🟢 | Fully free, self-hostable | Video calls; no account needed |
| **Google Meet** 🟢 | Free 1:1 and group calls | 60 min group limit on free |
| **Zoom** 🟡 | 40 min group meetings free | The standard; limited free |
| **Discord** 🟢 | Generous free tier | Voice/video/text; popular for teams |
| **Slack** 🟡 | 90 days message history free | The standard team chat |
| **Mattermost** 🟢 | Self-hosted, open-source | Slack replacement |
| **Zulip** 🟢 | Self-hosted free; free cloud for FOSS | Threaded async chat |
| **Loom** 🟡 | 25 videos, 5 min each free | Async video messages |
| **Tella** 🟡 | Free with limits | Screen + camera recording |
| **Notion** 🟢 | Collaborative docs + wikis | Team knowledge base |
| **Coda** 🟡 | Free for makers | Doc + spreadsheet hybrid |
| **Confluence** 🟡 | 10 users free | Atlassian wiki |
| **BookStack** 🟢 | Self-hosted, open-source | Confluence alternative; clean |

---

## 🔢 Diagramming & Visual Thinking

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **draw.io / diagrams.net** 🟢 | Fully free, open-source | Best free diagramming tool |
| **Excalidraw** 🟢 | Fully free, open-source | Hand-drawn infinite canvas |
| **tldraw** 🟢 | Fully free, open-source | Clean infinite canvas; embeddable |
| **Mermaid.js** 🟢 | Fully free, open-source | Diagrams from code in Markdown |
| **PlantUML** 🟢 | Fully free, open-source | UML from text; many diagram types |
| **Whimsical** 🟢 | 4 boards free | Wireframes + flowcharts + sticky notes |
| **Miro** 🟢 | 3 boards free | Collaborative whiteboard |
| **Lucidchart** 🟡 | 3 editable docs free | Flowcharts + diagrams |
| **FigJam** 🟡 | Part of Figma free plan | Design-adjacent whiteboarding |
| **Markmap** 🟢 | Fully free, open-source | Mindmaps from Markdown |
| **Obsidian Canvas** 🟢 | Bundled in Obsidian | Spatial note canvas |

---

## 🗂️ Knowledge Management & PKM

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Obsidian** 🟢 | Free personal; local-first Markdown | Best PKM tool; huge plugin ecosystem |
| **Logseq** 🟢 | Fully free, open-source | Outliner + graph; Roam-like |
| **Roam Research** 🔵 | $15/month; no free tier | Influenced whole PKM category |
| **Foam** 🟢 | Fully free, open-source | VS Code + Markdown PKM |
| **Dendron** 🟢 | Fully free, open-source | VS Code hierarchical notes |
| **Athens Research** 🟢 | Fully free, open-source | Roam-like; FOSS |
| **Trilium Notes** 🟢 | Self-hosted, open-source | Hierarchical notes; powerful |
| **AppFlowy** 🟢 | Fully free, open-source | Notion alternative; local-first |
| **AFFiNE** 🟢 | Fully free, open-source | Notion + Miro in one; local-first |

---

## 🧲 Download & Media Tools

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **yt-dlp** 🟢 | Fully free, open-source | Download video/audio from 1000+ sites |
| **FFmpeg** 🟢 | Fully free, open-source | Convert any audio/video format |
| **VLC Media Player** 🟢 | Fully free, open-source | Play any file format |
| **mpv** 🟢 | Fully free, open-source | Minimal, powerful media player |
| **Kodi** 🟢 | Fully free, open-source | Home theater media center |
| **qBittorrent** 🟢 | Fully free, open-source | Best FOSS torrent client |
| **Transmission** 🟢 | Fully free, open-source | Lightweight torrent client |
| **aria2** 🟢 | Fully free, open-source | CLI download manager; parallel |
| **Free Download Manager** 🟢 | Free | GUI download + torrent manager |
| **Calibre** 🟢 | Fully free, open-source | Ebook management + conversion |

---

## 🧑‍⚖️ Legal & Research Tools

### Legal Research (Free)

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **CourtListener** 🟢 | Fully free | 10M+ US court opinions; PACER alternative |
| **PACER (US Federal Courts)** 🟡 | $0.10/page; free under $30/quarter | Official US federal court documents |
| **Google Scholar (Case Law)** 🟢 | Free US case law search | Federal + state courts; basic |
| **Caselaw Access Project (Harvard)** 🟢 | 40M+ US cases free to read | Full text; bulk download available |
| **FindLaw** 🟢 | Free legal information | Statutes, case law, guides |
| **Justia** 🟢 | Free US law database | Opinions, regulations, codes |
| **Cornell LII** 🟢 | Fully free | US Code, CFR, state law |
| **Free Law Project** 🟢 | FOSS legal tools; Eyecite | Citation extractor; open legal data |
| **OpenStates** 🟢 | Free state legislation data | API + bulk download |
| **GovTrack** 🟢 | Free US Congress tracking | Bills, votes, legislators |

### Academic Research

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Google Scholar** 🟢 | Free academic search | Most comprehensive academic search |
| **Semantic Scholar** 🟢 | Fully free; AI-powered | Best free AI research discovery |
| **Unpaywall** 🟢 | Free browser extension | Find legal free PDFs of papers |
| **Open Access Button** 🟢 | Fully free | Find legal open-access papers |
| **PubMed** 🟢 | Fully free | Biomedical + life sciences |
| **arXiv** 🟢 | Fully free | Physics, math, CS, econ preprints |
| **bioRxiv / medRxiv** 🟢 | Fully free | Biology + medicine preprints |
| **SSRN** 🟢 | Free basic | Social science preprints |
| **DOAJ** 🟢 | Fully free | Directory of open access journals |
| **BASE** 🟢 | 300M+ docs free | Bielefeld academic search engine |
| **CORE** 🟢 | Fully free | Aggregates open-access research |
| **Connected Papers** 🟢 | 5 graphs/month free | Visual paper relationship graph |
| **Research Rabbit** 🟢 | Fully free (in beta) | "Spotify for research papers" |
| **Litmaps** 🟢 | Free tier | Citation network maps |
| **Elicit** 🟡 | 5,000 credits/month free | AI research paper analysis |

### Citation Management

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Zotero** 🟢 | Free; 300 MB cloud; open-source | The gold standard; browser ext; Word/Docs plugins |
| **Mendeley** 🟢 | 2 GB cloud storage free | Elsevier; PDF reader + annotations |
| **JabRef** 🟢 | Fully free, open-source | BibTeX/LaTeX focused; local |
| **BibTeX / BibLaTeX** 🟢 | Bundled with LaTeX | The standard for academic LaTeX docs |
| **Juris-M** 🟢 | Free; Zotero fork | Multi-language legal citations |

---

## 💼 CRM & Business Tools

### Customer Relationship Management

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Twenty** 🟢 | Self-hosted, open-source | Modern Salesforce alternative; great UI |
| **SuiteCRM** 🟢 | Self-hosted, open-source | PHP; full-featured; Salesforce alternative |
| **EspoCRM** 🟢 | Self-hosted, open-source | Clean UI; Docker easy setup |
| **Vtiger CRM** 🟢 | Self-hosted, open-source | 4.5M+ downloads; email + automation |
| **HubSpot CRM** 🟢 | Free forever CRM core | Industry standard; generous free tier |
| **Odoo CRM** 🟢 | Community edition free | Kanban pipeline; Python-based |
| **Flectra** 🟢 | Self-hosted, open-source | Odoo fork; modular ERP+CRM |
| **Monica** 🟢 | Self-hosted, open-source | Personal CRM for relationships |
| **Krayin CRM** 🟢 | Self-hosted, open-source | Laravel-based; modern |
| **Corteza** 🟢 | Self-hosted, open-source | Low-code CRM platform |

### Email Marketing

| Service | Free Tier | Notes |
|---|---|---|
| ⭐ **Brevo (Sendinblue)** 🟢 | 300 emails/day, unlimited contacts | Best free tier for email marketing |
| **Mailchimp** 🟢 | 500 contacts, 1k sends/month | The standard; good automations |
| **Listmonk** 🟢 | Self-hosted, open-source | Best self-hosted newsletter tool |
| **Mailtrain** 🟢 | Self-hosted, open-source | Mailchimp alternative |
| **Mautic** 🟢 | Self-hosted, open-source | Full marketing automation platform |
| **MailerLite** 🟢 | 1,000 subscribers, 12k emails/month | Clean UI; good free tier |
| **Sendy** 🟡 | $99 one-time (Amazon SES backend) | Cheapest scale option |
| **Ghost** 🟢 | Self-hosted free; newsletter built-in | Blog + newsletter in one |
| **Substack** 🟢 | Free until monetization | Built-in audience; 10% on paid |

### HR & People Management

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **OrangeHRM** 🟢 | Community edition free; open-source | Full HR suite; self-hosted |
| **IceHRM** 🟢 | Self-hosted, open-source | Lightweight HR management |
| **OpenHRMS** 🟢 | Self-hosted, open-source | Odoo-based HR system |
| **Factorial** 🟡 | Free trial | Modern HR for SMBs |
| **Zoho People** 🟢 | 5 employees free | Time off, attendance, HR |
| **Homebase** 🟢 | 1 location free | Scheduling + time tracking |

### Applicant Tracking (ATS)

| Tool | Free Tier | Notes |
|---|---|---|
| **OpenCATS** 🟢 | Self-hosted, open-source | PHP-based ATS; full-featured |
| **Comeet (Spark Hire)** 🟡 | Free trial | Interview scheduling |
| **Breezy HR** 🟡 | 1 active position free | Drag-and-drop pipeline |
| **Loxo** 🟢 | Free tier; 800M+ candidate DB | AI candidate sourcing on free |

---

## 📊 Data Visualization & BI

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Metabase** 🟢 | Self-hosted, open-source | Best free BI; SQL + no-code queries |
| **Apache Superset** 🟢 | Fully free, open-source | Powerful; Airbnb-born |
| **Grafana** 🟢 | Self-hosted free; cloud free tier | Metrics + logs + dashboards |
| **Redash** 🟢 | Self-hosted, open-source | SQL + charts; clean |
| **Evidence** 🟢 | Fully free, open-source | Markdown + SQL data reports |
| **Observable** 🟡 | Free for public notebooks | D3-powered data journalism |
| **Streamlit** 🟢 | Fully free; free cloud hosting | Python data apps in minutes |
| **Dash (Plotly)** 🟢 | Fully free, open-source | Python + React dashboards |
| **Perspective** 🟢 | Fully free, open-source | Real-time data tables (J.P.Morgan) |
| **RAWGraphs** 🟢 | Free, open-source, browser-based | Upload CSV, get beautiful charts |
| **Datawrapper** 🟡 | Free for public charts | Embed charts in articles |
| **Flourish** 🟡 | Free for public projects | Animated + interactive charts |
| **Kepler.gl** 🟢 | Fully free, open-source | Geospatial data visualization |
| **DeckGL** 🟢 | Fully free, open-source | WebGL large-scale data viz |
| **Chart.js** 🟢 | Fully free, open-source | Simple JS chart library |
| **D3.js** 🟢 | Fully free, open-source | Most powerful JS viz library |
| **Vega-Lite** 🟢 | Fully free, open-source | Declarative JSON chart grammar |
| **Observable Plot** 🟢 | Fully free, open-source | Concise exploratory data viz |
| **ECharts (Apache)** 🟢 | Fully free, open-source | Feature-rich JS charts |

---

## 🤝 Open Data & Public APIs

| Source | Category | Notes |
|---|---|---|
| ⭐ **data.gov** 🟢 | US government data | 200k+ datasets |
| **data.europa.eu** 🟢 | EU open data | Official EU datasets |
| **World Bank Open Data** 🟢 | Global economics | 17k+ indicators |
| **UN Data** 🟢 | Global statistics | UN agency datasets |
| **Our World in Data** 🟢 | Research data | Charts + downloadable data |
| **NASA Open Data** 🟢 | Space + earth science | APIs + bulk datasets |
| **OpenWeatherMap** 🟡 | 1,000 API calls/day free | Weather data API |
| **Open-Meteo** 🟢 | Fully free, open-source | No API key needed; weather API |
| **REST Countries** 🟢 | Fully free | Country info API |
| **OpenFDA** 🟢 | Fully free | US drug + device data API |
| **OpenStreetMap** 🟢 | Fully free | Map data; tile server |
| **Overpass API** 🟢 | Fully free | OSM query API |
| **PokéAPI** 🟢 | Fully free | Pokémon data API (learning tool) |
| **JSONPlaceholder** 🟢 | Fully free | Fake REST API for testing |
| **The Movie DB (TMDB)** 🟢 | Free API key | Movie + TV metadata |
| **Open Library API** 🟢 | Fully free | Book data + covers |
| **MusicBrainz** 🟢 | Fully free, open-source | Music metadata database |
| **Wikidata** 🟢 | Fully free | Structured Wikipedia data |
| **Common Crawl** 🟢 | Fully free | Petabytes of web crawl data |

---

## 🌱 Environmental & Sustainability Tools

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **GreenFrame** 🟡 | Free tier | Measure website carbon footprint |
| **Website Carbon Calculator** 🟢 | Fully free | websitecarbon.com |
| **Electricity Maps** 🟡 | Free tier | Real-time CO₂ intensity by region |
| **OpenClimateData** 🟢 | Fully free | Open climate datasets |
| **Climate TRACE** 🟢 | Fully free | Emissions tracking by sector/country |
| **IPCC Data Distribution Centre** 🟢 | Fully free | Official IPCC climate data |
| **Open Energy Data Initiative** 🟢 | Fully free | US energy datasets |
| **Eco-Bot.net** 🟢 | Fully free | Ecological footprint calculator |
| **EcoGrader** 🟢 | Partially free | Website sustainability scoring |

---

## 🧑‍🎨 Typography & Font Tools

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **FontForge** 🟢 | Fully free, open-source | Create and edit fonts |
| **Glyphr Studio** 🟢 | Fully free, open-source | Web-based font editor |
| **Birdfont** 🟢 | Fully free, open-source | Font editor; TTF/SVG/EOT |
| **Google Fonts** 🟢 | 1,500+ fonts, open-source | CSS API; most used font service |
| **Bunny Fonts** 🟢 | Google Fonts-compatible | GDPR-friendly; EU CDN |
| **Fontsource** 🟢 | NPM-based; self-host fonts | No CDN dependency |
| **Font Squirrel** 🟢 | Free commercial-use fonts | Webfont generator included |
| **WhatFont** 🟢 | Free browser extension | Identify any font on any webpage |
| **Wakamai Fondue** 🟢 | Fully free | Inspect font capabilities |
| **Transfonter** 🟢 | Fully free | Convert fonts to web formats |
| **Variable Fonts** 🟢 | v-fonts.com; fully free | Explore variable font demos |
| **Typescale** 🟢 | Fully free | Create typographic scale |

---

## 🖼️ Image Tools (Web-Based, Free)

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Squoosh** 🟢 | Fully free; Google | Best image compression in browser |
| **remove.bg** 🟡 | 1 free preview/month | AI background removal |
| **Cleanup.pictures** 🟢 | Limited free | AI object removal from photos |
| **Upscayl** 🟢 | Fully free, open-source | AI image upscaling; local |
| **BIRME** 🟢 | Fully free | Batch image resize in browser |
| **Convertio** 🟡 | 10 conversions/day free | Image + file format conversion |
| **Photopea** 🟢 | Fully free; browser PSD editor | Handle PSD/XCF/AI/Sketch files |
| **Pixlr E** 🟢 | Free in browser | AI-powered Photoshop-like |
| **IMG2GO** 🟢 | Free with limits | Image editing + conversion |
| **TinyPNG / TinyJPG** 🟢 | 20 images/month free | Popular compression tool |
| **Compressor.io** 🟢 | Free for single images | Lossy + lossless |
| **SVGCrop** 🟢 | Fully free | SVG crop and resize |
| **SVGOMG** 🟢 | Fully free, open-source | SVG optimizer |
| **JPEG.rocks** 🟢 | Fully free | Privacy-focused JPEG optimizer |

---

## 🎨 Color Tools

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Coolors** 🟢 | Free palette generator | Most popular color tool |
| **Paletton** 🟢 | Fully free | Color wheel + harmony schemes |
| **Adobe Color** 🟢 | Fully free | Color wheel + trends |
| **Colorhunt** 🟢 | Fully free | Curated color palettes |
| **Happyhues** 🟢 | Fully free | Curated UI color palettes |
| **Reasonable Colors** 🟢 | Fully free, open-source | Accessible color system |
| **Open Color** 🟢 | Fully free, open-source | UI color scheme; Figma-ready |
| **Radix Colors** 🟢 | Fully free, open-source | Accessible color scales (from Radix UI) |
| **Tailwind Colors** 🟢 | Fully free | Tailwind CSS palette generator |
| **Colorable** 🟢 | Fully free, open-source | WCAG contrast checker |
| **WhoCanUse** 🟢 | Fully free | Check color contrast for disabilities |
| **Poline** 🟢 | Fully free | Perceptually uniform color palettes |

---

## 🔊 Text-to-Speech & Voice Tools

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Kokoro TTS** 🟢 | Fully free, open-source | Local neural TTS; high quality |
| **Coqui TTS** 🟢 | Fully free, open-source | FOSS neural TTS library |
| **Mimic3 (Mycroft)** 🟢 | Fully free, open-source | Privacy-first TTS |
| **eSpeak NG** 🟢 | Fully free, open-source | Lightweight; 100+ languages |
| **Balabolka** 🟢 | Fully free; Windows | TTS using SAPI voices |
| **NaturalReader** 🟡 | Free basic | Browser + desktop TTS |
| **ElevenLabs** 🟡 | 10k chars/month free | Best AI voice cloning |
| **PlayHT** 🟡 | 12.5k chars/month free | Voice cloning |
| **Murf** 🟡 | 10 min/month free | AI voiceover |
| **GTTS (Google TTS)** 🟢 | Free Python library | Basic; 50+ languages |
| **Whisper (OpenAI)** 🟢 | Fully free, open-source | Best FOSS speech-to-text |
| **Vosk** 🟢 | Fully free, open-source | Offline speech recognition; 20+ languages |
| **Deepgram** 🟡 | $200 free credit | API STT; fast + accurate |

---

## 🎮 Emulation & Retro

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **RetroArch** 🟢 | Fully free, open-source | Multi-system emulator frontend |
| **MAME** 🟢 | Fully free, open-source | Arcade machine emulation |
| **PCSX2** 🟢 | Fully free, open-source | PS2 emulator |
| **RPCS3** 🟢 | Fully free, open-source | PS3 emulator |
| **Dolphin** 🟢 | Fully free, open-source | GameCube + Wii emulator |
| **Citra** 🟢 | Fully free, open-source | 3DS emulator |
| **yuzu / Ryujinx** 🟢 | Fully free, open-source | Nintendo Switch emulators |
| **DosBox** 🟢 | Fully free, open-source | DOS game emulation |
| **ScummVM** 🟢 | Fully free, open-source | Classic adventure game engine |
| **VICE** 🟢 | Fully free, open-source | Commodore 64 emulator |
| **86Box** 🟢 | Fully free, open-source | IBM PC emulator |

---

## 🧬 AI Tools (Expanded)

### Local AI / Privacy-First

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Ollama** 🟢 | Fully free, open-source | Run Llama/Mistral/Phi/Gemma locally |
| **LM Studio** 🟢 | Fully free | GUI for local LLMs; no code needed |
| **Jan** 🟢 | Fully free, open-source | Privacy-first local AI assistant |
| **GPT4All** 🟢 | Fully free, open-source | Cross-platform local LLM runner |
| **llamafile** 🟢 | Fully free, open-source | Single-file LLM by Mozilla |
| **AnythingLLM** 🟢 | Fully free, open-source | RAG + chat over your documents |
| **PrivateGPT** 🟢 | Fully free, open-source | 100% offline document Q&A |
| **LocalAI** 🟢 | Fully free, open-source | OpenAI API-compatible local inference |
| **Open WebUI** 🟢 | Fully free, open-source | ChatGPT-like UI for Ollama |

### AI Image Generation (Local)

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **ComfyUI** 🟢 | Fully free, open-source | Node-based Stable Diffusion; most powerful |
| **AUTOMATIC1111** 🟢 | Fully free, open-source | Classic SD web UI; huge extension ecosystem |
| **Forge** 🟢 | Fully free, open-source | Faster AUTOMATIC1111 fork |
| **InvokeAI** 🟢 | Fully free, open-source | Clean canvas-based SD UI |
| **Fooocus** 🟢 | Fully free, open-source | Minimal; Midjourney-style ease |
| **StableSwarmUI** 🟢 | Fully free, open-source | Multi-backend; tab-based |

### AI Music Generation

| Tool | Free Tier | Notes |
|---|---|---|
| **Suno** 🟡 | 50 songs/day free | Best AI music from text prompts |
| **Udio** 🟡 | Free tier with limits | AI music generation |
| **MusicGen (Meta)** 🟢 | Fully free, open-source | FOSS music generation; HuggingFace |
| **AudioCraft (Meta)** 🟢 | Fully free, open-source | Audio/sound/music generation |
| **Stable Audio** 🟡 | Free credits | Stability AI music generation |

### AI Writing & Productivity

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Claude** 🟢 | Free tier; Sonnet 4.6 | Anthropic; strong reasoning + long context |
| **ChatGPT** 🟢 | GPT-4o free | OpenAI; most widely used |
| **Gemini** 🟢 | Gemini 2.0 Flash free | Google; integrated with Workspace |
| **Mistral Le Chat** 🟢 | Free | European; strong multilingual |
| **Perplexity** 🟢 | Free with daily limits | AI search with citations |
| **Copilot (Microsoft)** 🟢 | Free via Edge/Bing | GPT-4o via Microsoft |
| **NotebookLM** 🟢 | Fully free | Google; chat with your documents |
| **Notion AI** 🟡 | 20 free uses | AI in Notion workspace |

---

## 🗺️ Personal Knowledge & Second Brain

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Obsidian** 🟢 | Free personal use; local-first | Best PKM; graph view; 1000+ plugins |
| **Logseq** 🟢 | Fully free, open-source | Outliner + daily notes + graph |
| **AppFlowy** 🟢 | Fully free, open-source | Notion alternative; Rust + Flutter |
| **AFFiNE** 🟢 | Fully free, open-source | Notion + Miro hybrid; local-first |
| **Foam** 🟢 | Fully free, open-source | Roam-like in VS Code |
| **Dendron** 🟢 | Fully free, open-source | Hierarchical VS Code notes |
| **Athens** 🟢 | Fully free, open-source | Bidirectional links; Roam-like |
| **Trilium Notes** 🟢 | Self-hosted, open-source | Complex hierarchical notes; scripting |
| **Joplin** 🟢 | Fully free, open-source | Markdown notebooks; E2E encryption |
| **Capacities** 🟡 | Free tier | Object-based notes; typed content |
| **Heptabase** 🟡 | 7-day free trial | Visual whiteboard-based PKM |

---

## 🕹️ Creative Coding & Generative Art

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **p5.js** 🟢 | Fully free, open-source | JavaScript creative coding; Processing successor |
| **Processing** 🟢 | Fully free, open-source | The OG creative coding platform |
| **TouchDesigner** 🟡 | Free non-commercial license | Real-time visual programming |
| **openFrameworks** 🟢 | Fully free, open-source | C++ creative coding toolkit |
| **GLSL Sandbox** 🟢 | Fully free | Browser-based GLSL shader editor |
| **Shadertoy** 🟢 | Fully free | Share + explore GLSL shaders |
| **hydra** 🟢 | Fully free, open-source | Browser-based livecoding synth video |
| **Sonic Pi** 🟢 | Fully free, open-source | Code-based music livecoding |
| **TidalCycles** 🟢 | Fully free, open-source | Live coding patterns + music |
| **Max/MSP** 🔵 | 30-day trial | Visual programming for media |
| **Pure Data** 🟢 | Fully free, open-source | Max/MSP FOSS alternative |
| **vvvv** 🟢 | Free for non-commercial | Visual + textual live programming |
| **cables.gl** 🟢 | Free for public patches | WebGL creative coding |
| **Fragment Shader** 🟢 | Fully free | Online GLSL editor |
| **Nannou** 🟢 | Fully free, open-source | Rust creative coding framework |
| **Cinder** 🟢 | Fully free, open-source | C++ creative coding library |

---

## 📡 Decentralized & Web3 Tools (FOSS)

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **IPFS** 🟢 | Fully free, open-source | Distributed file system; content-addressed |
| **Filecoin** 🟢 | Free protocol; storage paid | Decentralized storage incentive layer |
| **Ethereum** 🟢 | Free to use; gas fees apply | Smart contract platform |
| **Hardhat** 🟢 | Fully free, open-source | Ethereum dev environment |
| **Foundry** 🟢 | Fully free, open-source | Fast Solidity testing framework |
| **Truffle** 🟢 | Fully free, open-source | Ethereum dev framework |
| **Ganache** 🟢 | Fully free, open-source | Local blockchain for testing |
| **OpenZeppelin** 🟢 | Fully free, open-source | Audited smart contract library |
| **Metamask** 🟢 | Fully free browser wallet | Most popular Ethereum wallet |
| **Uniswap** 🟢 | Free protocol; gas fees | DEX protocol; open-source |
| **Radicle** 🟢 | Fully free, open-source | Decentralized code collaboration |
| **Nostr** 🟢 | Free protocol + clients | Censorship-resistant social protocol |
| **ActivityPub** 🟢 | Free open standard | Fediverse protocol (Mastodon etc.) |
| **Solid (W3C)** 🟢 | Free open standard | Personal data pods; Tim Berners-Lee |

---

## 🔌 Hardware & IoT

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Arduino IDE** 🟢 | Fully free, open-source | Microcontroller programming |
| **PlatformIO** 🟢 | Fully free | Advanced embedded dev IDE |
| **ESPHome** 🟢 | Fully free, open-source | ESP32/ESP8266 YAML firmware |
| **Tasmota** 🟢 | Fully free, open-source | ESP8266/32 open firmware |
| **Micropython** 🟢 | Fully free, open-source | Python on microcontrollers |
| **CircuitPython** 🟢 | Fully free, open-source | Adafruit's Python for hardware |
| **Home Assistant** 🟢 | Fully free, open-source | The standard home automation |
| **Node-RED** 🟢 | Fully free, open-source | Low-code IoT + automation flows |
| **MQTT (Mosquitto)** 🟢 | Fully free, open-source | Lightweight IoT messaging |
| **OpenHAB** 🟢 | Fully free, open-source | Home automation alternative |
| **Domoticz** 🟢 | Fully free, open-source | Lightweight home automation |
| **Zigbee2MQTT** 🟢 | Fully free, open-source | Zigbee device bridge |
| **Fritzing** 🟡 | Small donation | PCB + breadboard design |
| **KiCAD** 🟢 | Fully free, open-source | Professional PCB design |
| **Wokwi** 🟢 | Free; browser-based | Arduino + ESP32 simulator |

---

## 🌍 Internationalization & Localization

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Weblate** 🟢 | Self-hosted, open-source; free cloud for FOSS | Best translation management |
| **Poedit** 🟢 | Free basic; cross-platform | PO/POT file editor for gettext |
| **Lokalize** 🟢 | Fully free, open-source | KDE translation tool |
| **Pontoon** 🟢 | Self-hosted, open-source | Mozilla's translation platform |
| **i18next** 🟢 | Fully free, open-source | JS internationalization framework |
| **FormatJS** 🟢 | Fully free, open-source | React/JS i18n (react-intl) |
| **Fluent** 🟢 | Fully free, open-source | Mozilla's localization system |
| **Crowdin** 🟡 | Free for open-source | Translation management platform |
| **Transifex** 🟡 | Free for open-source | Translation platform |

---

## 🖥️ Desktop App Development

| Tool | Free Tier | Notes |
|---|---|---|
| ⭐ **Tauri** 🟢 | Fully free, open-source | Web tech → native; Rust backend; tiny binaries |
| **Electron** 🟢 | Fully free, open-source | JS/HTML/CSS → desktop; VS Code uses it |
| **Qt (open-source)** 🟢 | Free for FOSS projects | C++ + QML; powerful |
| **GTK** 🟢 | Fully free, open-source | GNOME UI toolkit; C/Python/Rust |
| **wxWidgets** 🟢 | Fully free, open-source | Native UI on all platforms |
| **Flutter (Desktop)** 🟢 | Fully free | Dart; Win/Mac/Linux from one codebase |
| **MAUI (.NET)** 🟢 | Fully free | Microsoft; C# cross-platform |
| **Avalonia UI** 🟢 | Fully free, open-source | .NET cross-platform UI |
| **Fyne** 🟢 | Fully free, open-source | Go GUI framework |
| **Dear ImGui** 🟢 | Fully free, open-source | C++ immediate mode GUI |
| **Slint** 🟢 | Free for FOSS | Rust/C++ declarative UI |

---

## 📦 Package Registries & Distribution

| Service | Free Tier | Notes |
|---|---|---|
| **npm** 🟢 | Unlimited public packages | Node.js package registry |
| **PyPI** 🟢 | Unlimited public packages | Python package registry |
| **crates.io** 🟢 | Unlimited public crates | Rust package registry |
| **Maven Central** 🟢 | Free for open-source | Java/JVM packages |
| **Packagist** 🟢 | Free for public | PHP/Composer registry |
| **RubyGems.org** 🟢 | Free for public | Ruby gem registry |
| **pub.dev** 🟢 | Free for public | Dart/Flutter packages |
| **JSR (Deno)** 🟢 | Fully free | Modern JS/TS registry |
| **Homebrew Formulae** 🟢 | Fully free | macOS/Linux package listing |
| **Flathub** 🟢 | Free Linux app distribution | Flatpak app store for Linux |
| **Snapcraft** 🟢 | Free for open-source | Canonical's Linux app store |
| **AUR (Arch Linux)** 🟢 | Community; fully free | Arch Linux user repository |

---

## 🎯 Developer Tools (Bonus Round)

| Tool | Category | Notes |
|---|---|---|
| ⭐ **Hurl** 🟢 | HTTP testing | Plain-text HTTP test files; CI-friendly |
| **Insomnia** 🟢 | API client | REST/GraphQL/gRPC; local storage |
| **Bruno** 🟢 | API client | Git-friendly; local-first |
| **Mockoon** 🟢 | API mocking | Desktop mock server |
| **Postman** 🟡 | Free for individuals | API platform |
| **Newman** 🟢 | Postman CLI | Run Postman collections in CI |
| **k6** 🟢 | Load testing | JS-based; CI-friendly |
| **Locust** 🟢 | Load testing | Python; easy scripting |
| **Gatling** 🟢 | Load testing | Scala; detailed reports |
| **SonarQube Community** 🟢 | Code quality | Self-hosted; 25+ languages |
| **Codecov** 🟢 | Code coverage | Free for open-source |
| **Coveralls** 🟢 | Code coverage | Free for open-source |
| **Dependabot** 🟢 | Dependency updates | Built into GitHub; auto-PRs |
| **Renovate** 🟢 | Dependency updates | More powerful than Dependabot |
| **pre-commit** 🟢 | Git hooks | Framework for multi-language hooks |
| **Danger** 🟢 | Code review automation | Automate PR checks |
| **Act** 🟢 | Local CI | Run GitHub Actions locally |
| **Earthly** 🟢 | Build system | Reproducible builds; Makefile + Docker |
| **Dagger** 🟡 | Portable CI | Code-based CI pipelines |
| **Tilt** 🟢 | Dev environment | Live-update k8s dev workflow |
| **Skaffold** 🟢 | Kubernetes dev | Auto-build + deploy on file change |
| **Garden** 🟡 | Dev automation | Dev environments + CI |
| **lefthook** 🟢 | Git hooks | Faster Husky alternative |
| **CSpell** 🟢 | Spell checker | Code-aware spell checker CLI |
| **editorconfig** 🟢 | Code style | Consistent editor settings across IDEs |
| **dotenv** 🟢 | Env management | Load .env files; every language |
| **direnv** 🟢 | Shell env | Per-directory shell environments |
| **watchexec** 🟢 | File watcher | Run commands on file changes |
| **entr** 🟢 | File watcher | Simple file-change trigger |
| **hyperfine** 🟢 | Benchmarking | CLI command benchmarking tool |
| **tokei** 🟢 | Code stats | Count code lines by language |
| **scc** 🟢 | Code stats | Like tokei but faster |
| **delta** 🟢 | Git diff | Beautiful syntax-highlighted diffs |
| **difftastic** 🟢 | Structural diff | Language-aware diffing |
| **gh (GitHub CLI)** 🟢 | GitHub CLI | Official GitHub CLI tool |
| **glab (GitLab CLI)** 🟢 | GitLab CLI | Official GitLab CLI tool |
| **forgejo-cli** 🟢 | Forgejo CLI | CLI for Forgejo/Gitea instances |

---

## 📚 Meta Resources

- **[free-for.dev](https://free-for.dev)** — The canonical community-maintained list (70+ categories, 1,600+ contributors)
- **[GitHub: ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev)** — Source repo; submit PRs
- **[OSS Alt](https://ossalt.com)** — Self-hosting guides and open-source alternatives
- **[AlternativeTo](https://alternativeto.net)** — Find alternatives to any software
- **[Altworthy](https://altworthy.com/)** — Find alternatives to Big Tech apps with a free plan and check who owns them
- **[Product Hunt](https://producthunt.com)** — Discover new tools
- **[Hacker News](https://news.ycombinator.com)** — Community discussions on tools and free tiers

---

## Contributing

Found a free tier that's missing or outdated? PRs welcome!

**Guidelines:**
- Must be genuinely free (not just a trial unless noted)
- Must be useful for developers, designers, or makers
- Must be currently active and maintained
- Always-free tiers preferred over time-limited trials

---

*Last updated: May 2026 · Star ⭐ this repo if it helped you build something awesome for free.*
