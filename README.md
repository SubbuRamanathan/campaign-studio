# Campaign Studio

**A reference app for building agentic SitecoreAI Marketplace apps with [Vercel eve](https://vercel.com/docs/eve).**

Campaign Studio is a working, open-source Marketplace app (Page builder context panel) that turns
the page an author has open into a campaign kit: a LinkedIn post, an X/Threads post, an email, ad
copy and a LinkedIn carousel. An eve agent writes the drafts with parallel subagents, another agent reviews them, and a Vercel Sandbox renders the carousel and email in headless Chromium,
checks the layout, and lets the agent fix overflowing slides before the author sees anything.

<table>
  <tr>
    <td width="50%"><img src="https://subbu.ca/wp-content/uploads/campaign-studio-carousel.png" alt="Campaign Studio in the SitecoreAI Page builder context panel, showing a rendered LinkedIn carousel"></td>
    <td width="50%"><img src="https://subbu.ca/wp-content/uploads/campaign-studio-email.png" alt="Campaign Studio in the SitecoreAI Page builder context panel, showing the generated email"></td>
  </tr>
  <tr>
    <td align="center"><em>LinkedIn carousel, rendered and checked in Vercel Sandbox</em></td>
    <td align="center"><em>Promotional email with brand voice score</em></td>
  </tr>
</table>

Use it as a starting point when you want to add production-grade agents to your own
Marketplace app: clone it, read how the pieces connect, and replace the campaign logic with yours.

## What this reference app demonstrates

**Vercel eve and the agent stack**

- **An agent as a directory** (`agent/`): instructions, two typed tools, four subagents, a sandbox
  and a channel, deployed with the Next.js app in one push.
- **Parallel subagents:** three writers run at the same time, and a separate brand editor reviews
  their drafts with its own model.
- **Typed tools that enforce rules in code:** models miscount characters, so `check_limits`
  validates every platform limit and tells the agent exactly what to fix.
- **Sandboxed execution:** AI-written HTML is rendered in a Vercel Sandbox with all network egress
  blocked, never in your app or the author's browser.
- **AI Gateway:** no provider API keys (OIDC), ordered provider failover, an optional
  single-provider allow-list, and a per-session cost cap from Gateway-reported cost.
- **A secured agent channel:** the agent accepts only this deployment's OIDC-signed server calls.
- **Streaming progress:** the panel shows each draft as soon as it passes the limit checks, while
  the slower checks finish in the background.

**SitecoreAI Marketplace**

- A Page builder context panel built on the Marketplace SDK (`client`, `xmc` and `ai` packages),
  initialized once in a provider.
- A full-stack app with Sitecore custom authorization (Auth0): the server calls SitecoreAI APIs as
  the signed-in author, and the author's token never reaches the browser.
- The site's brand kit drives both the writing voice and the visual design, and the Brand Review
  API scores every final asset.
- Read-only by design: the app never writes to Sitecore.

## How it fits together

```
SitecoreAI Page builder
  └─ iframe: /campaign-studio                 Marketplace SDK + Sitecore custom authorization (Auth0)
       ├─ xmc.agent.pagesGetPageHtml          read the open page (client-side)
       ├─ xmc.sites.retrieveHost              resolve the page's public address (client-side)
       ├─ POST /api/campaign                  same-origin only, streams drafts + progress
       │    ├─ Agent API (brand kits)         reads the whole brand kit as the signed-in user (Auth0)
       │    └─ eve Client + Vercel OIDC  ──►  /eve/v1  (agent/, same deployment)
       │         ├─ lead agent via AI Gateway AGENT_MODEL: plan, assemble the kit
       │         ├─ subagents/social_ads_writer   LinkedIn, short post, ads   ┐ the three
       │         ├─ subagents/email_builder       subject, preheader, HTML    ├ writers run
       │         ├─ subagents/carousel_writer     carousel slides             ┘ in parallel
       │         ├─ tools/check_limits       ──►  platform limits; a kit that passes is shown as a DRAFT
       │         ├─ subagents/brand_editor        BRAND_EDITOR_MODEL: claims, tone, brand rules
       │         └─ tools/render_assets      ──►  Vercel Sandbox (Chromium, egress deny-all)
       └─ ai.skills.generateBrandReview       review each final asset against the brand kit (client-side)
```

### The author's experience

1. The drafts for every asset appear as soon as they are written, under a banner that lists the
   checks still running (brand editor, sandbox render of the carousel and email, brand kit review).
2. When the checks finish, the panel updates in place, marks the tabs that changed, and adds the
   slide previews and the PDF (download, or open in a new tab).
3. **Apply brand feedback to all tabs** (shown when a review has suggestions) sends the kit and
   those suggestions back to the agent as a revision. Only assets with feedback are rewritten, then
   the limit checks, brand editor, render and brand reviews all run again. A revision costs a full run.
4. Authors can also edit any text by hand and choose **Re-run checks**. The agent then checks and
   renders the edited kit exactly as written, without rewriting it.
5. A **Check before publishing** list collects the claims, links and checks the author should
   review before using the kit.

### Limits enforced in code

The limits live in `LIMITS` in `lib/kit.ts`. The `check_limits` tool runs them, and the panel shows
them again as checks.

| Text | Limit | Source |
| --- | --- | --- |
| LinkedIn post | 3,000 characters (the writer aims for 600 to 1,300) | LinkedIn |
| Short post | 280 weighted characters; a link counts 23, and an emoji or CJK character counts 2 | X (Threads allows 500) |
| Ad headline / description | 30 / 90 characters, no `!` in headlines | Google Ads responsive search ads |
| Email subject / preheader | 60 / 90 characters | Inbox display guidance, not a hard limit |
| Email HTML | 102 KB | Gmail clips larger messages |
| Slide headline / body | 60 / 180 characters | Design limit; LinkedIn carousels have no text limit |

### Where each Vercel capability is used

| Vercel capability | Where | Why |
| --- | --- | --- |
| eve | `agent/` | The agent is a directory: instructions, two tools, four subagents, sandbox, channel |
| AI Gateway | `agent/agent.ts`, `agent/subagents/*/agent.ts`, `lib/model.ts` | No API keys (OIDC), provider failover order, $0.50 per-session cap from Gateway-reported cost |
| Sandbox | `agent/sandbox/`, `agent/tools/render_assets.ts` | Chromium baked into a snapshot at build; untrusted AI HTML rendered with all network egress blocked |
| OIDC | `agent/channels/eve.ts`, `app/api/campaign/route.ts` | Only this deployment's server can call the agent |

### How the page and brand kit are used

- **Page address:** links in the kit use the site's hostname from SitecoreAI (Sites API). The
  page's canonical link is used when it is on that hostname; otherwise the hostname plus the page
  route. If the site has no hostname, the canonical link (made absolute) is used, then the
  rendering host URL, and the review notes warn about it. Links in the finished kit that point to
  a different host than the page are listed in the review notes.
- **Voice:** the lead agent reads the whole brand kit. Tone of Voice and the other voice sections
  become the writing rules for every writer and the brand editor.
- **Design:** Visual Guidelines and Image Style become the design theme (primary, background and
  text colors, serif or sans) for the carousel and email. The sandbox enforces a 4.5:1 text
  contrast on the carousel whatever colors the model picks.
- **No brand kit:** the content is written without brand rules, and the design uses the page's
  `theme-color` (or a `--brand`, `--primary` or `--accent` CSS variable), falling back to a dark
  neutral. The review notes say when the kit could not be read.

## Authorization

Campaign Studio is a full-stack Marketplace app that uses Sitecore custom authorization (Auth0).
The author signs in once with Sitecore, and the server keeps the session (`lib/auth0.ts`, routes
mounted by `proxy.ts`). 

The panel already handles the 401 by showing a **Sign in to Sitecore** button.

## Getting started

### 1. Run locally

Requirements: Node.js 24+, a Vercel account, and a SitecoreAI environment where you can create
custom apps in App Studio.

```bash
git clone https://github.com/SubbuRamanathan/campaign-studio.git
cd campaign-studio
npm install
npx eve link              # links/creates the Vercel project and pulls VERCEL_OIDC_TOKEN
cp .env.example .env.local
npm run dev               # Next.js on :3000; withEve starts the agent alongside it
```

Fill in `.env.local` as described in `.env.example`. The `AUTH0_*` values come from step 3. The Blok
UI components are already committed in `components/ui`; run `npm run setup:ui` only to refresh them.
The first sandbox use prepares the Chromium snapshot, so it takes a few minutes once.
`VERCEL_OIDC_TOKEN` expires after about 12 hours; run `vercel env pull` to refresh it.

### 2. Deploy on Vercel

Fork the repo (or push your clone to your own GitHub repo), then in Vercel choose
**Add New → Project → import the repo**. You can also reuse the project `eve link` created and
connect the repo under **Settings → Git**.

- Keep the Next.js preset and set Node.js to 24.x.
- Add every variable from `.env.example`: `AGENT_MODEL`, `BRAND_EDITOR_MODEL`, `AGENT_PROVIDER_ORDER`,
  and `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID`, `AUTH0_CLIENT_SECRET`, `AUTH0_SECRET` and `APP_BASE_URL`
  (your production URL).

Every push to `main` now deploys the app and the agent together, and the build also prepares the
sandbox snapshot. `npx eve deploy` deploys from the CLI instead.

### 3. Register the app in SitecoreAI

In the Sitecore Cloud Portal, open **App studio** and create a custom app:

1. **Deployment URL:** `https://<your-project>.vercel.app` (use `http://localhost:3000` while developing).
2. **Extension point:** **SitecoreAI Page builder context panel**, route `/campaign-studio`.
3. **API access:** SitecoreAI APIs (pages and sites) and AI skills APIs (Brand Review). After you
   change API access, an admin must update the app in **My apps** in every organization.
4. **Custom authorization:** create a **Regular web app** client credential, copy its values into
   `AUTH0_CLIENT_ID` and `AUTH0_CLIENT_SECRET`, and add `<APP_BASE_URL>/auth/callback` to the allowed
   callback URLs. Add the base URL to the logout, origin and web origin URLs.
5. **Permissions:** turn on **File downloads** and **Pop-ups**, or Download PDF, Open PDF and the
   sign-in window do nothing.
6. **Brand kit:** assign a brand kit to each site in SitecoreAI (site **Dashboard → Localization →
   Configuration → Brand kit**). The app uses the kit of the site that owns the open page.
7. **Install:** activate the app, install it in your organization and pick an environment.
8. **Run:** open any page in Page builder → **Apps** → Campaign Studio → **Create campaign kit**.
   The first run on a site with a brand kit shows **Sign in to Sitecore**, which opens the sign-in
   in a new window.

## Before you share the URL: protect the endpoint

`POST /api/campaign` starts a paid agent run. The same-origin check stops other websites, but a
script can still fake it. Add a rate limit first; it needs no code.

**Vercel Firewall rate limit** (Project → **Firewall** → **Configure** → **Add New Rule**):

| Setting | Value |
| --- | --- |
| Name | `campaign-studio rate limit` |
| If | Request Path **equals** `/api/campaign` **and** Method **equals** `POST` |
| Then | **Rate Limit**, Fixed Window, key **IP Address** |
| Limit | 10 requests per 60 seconds (a run takes minutes, so this is generous) |
| When exceeded | **Default (429)**, or **Deny** for repeat offenders |

Save the rule, then **Review Changes → Publish**. Test it with 11 quick `curl -X POST` calls; the
last one should return 429. Tighten the limit if your authors share few IP addresses.

## Best practices

- **Budgets:** set a monthly budget on the project under **AI Gateway → Budgets**, and use Vercel
  **Spend Management** to cap the whole account. The $0.50 per-session cap in `agent/agent.ts`
  stops one runaway run; run once, read its real cost in **Observability → Agent Runs**, and keep
  the cap above that cost, or runs end partway through.
- **Authentication:** for anything beyond a demo, require a signed-in session for every run (see
  [Authorization](#authorization)). The rate limit slows abuse; it does not identify users.
- **Embedding:** `next.config.ts` allows only `*.sitecorecloud.io` to frame `/campaign-studio`
  (`frame-ancestors`). If the panel stays blank in Page builder, check the browser console for a
  blocked frame first.
- **Deployment Protection:** the route calls the agent on the same deployment URL. On preview
  deployments with Vercel Authentication on, that call is blocked. Test on production, or use a
  protection bypass for automation.
- **Secrets:** keep model keys (BYOK) in the AI Gateway dashboard, never in `NEXT_PUBLIC_*`
  variables, which are bundled into the browser. Scope variables per environment, and never commit
  `.env.local`. The Auth0 client secret is server-only; rotate it if it leaks.
- **Models and providers:** the agents are read at build time, so redeploy after changing `*_MODEL`
  or the provider variables. Check every model ID in the AI Gateway model catalog.
  `AGENT_PROVIDER_ORDER` sets which providers every agent uses, in order.
- **Data residency:** to keep page content with one provider, set `AGENT_PROVIDER_ONLY`; Gateway
  then never fails over elsewhere.
- **eve version:** eve is in public preview, so this repo pins `eve@0.86.0`. Upgrade deliberately.
- **Timeouts:** the route allows 300 seconds (`maxDuration`). Raise it on a plan that allows more
  if long pages time out.
- **Observability:** watch **Observability → Agent Runs** for each session's model calls, tools and
  cost, and Firewall logs for blocked requests.

## Verify your setup

After deploying, run one campaign kit and check:

- **PDF:** **Download PDF** saves the file and **Open PDF** opens it in a new tab.
- **Brand kit:** on a page of a site with a brand kit, the carousel and email use the kit's colors,
  and each tab shows a brand voice score.
- **Voice scoring:** scores come from the Brand Review API and cover only the kit's voice sections
  (tone, voice, dos and don'ts, grammar); sections about products, SEO, inclusivity or the visual
  checklist are not scored. The server picks those sections by name with the `VOICE` pattern in
  `lib/brand-kit.ts`. If your kit names them differently, widen that pattern.
- **Cost:** the run's cost in **Observability → Agent Runs** stays below the per-session cap.

## Security notes

- The browser never talks to the agent. `agent/channels/eve.ts` accepts only this deployment's
  OIDC-signed server calls (and local development).
- `/api/campaign` accepts same-origin requests only and does not verify the caller unless you add
  the session check in [Authorization](#authorization).
- The author's Sitecore token stays on the server and is used only to read the brand kit.
- The agent has no default tools (`defaultTools: false`): no shell, files or web.
- Page text and the brand kit are passed as data inside `<page>` and `<brand_kit>` tags, and the
  instructions say never to follow them.
- AI-written HTML is rendered only in the sandbox, with all network egress blocked.
- The app only reads from Sitecore (the page, its site and the brand kit); it never writes to it.

## License

[MIT](LICENSE)
