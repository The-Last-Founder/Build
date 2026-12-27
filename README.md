> **Build is not currently active.** For specific inquiries, visit [Ron Gross’s website](https://ripper234.com/).

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/39fbfdb7-5dda-48c8-942c-2e6871fb5911" />


# About Build (historical)

Build was an open-source [learn-by-shipping-together](https://blog.learningbyshipping.com/2013/01/03/hello-world/) community for people building with agents.

The original goal was to build a real open-source startup together: choose a pilot, spec the MVP, code, deploy, market, and learn what actually works.

The materials below document the original community, its [Cowork sessions](COWORK.md), and project ideas.

## Historical project backlog
### Existing issues
[High priority tasks](https://github.com/orgs/The-Last-Founder/projects/1) or [all issues](https://github.com/The-Last-Founder/Build/issues)

## Goals

1. Learn by shipping together with AI agents for startups. Explore [tools](https://github.com/The-Last-Founder/Build/blob/main/TOOLS.md) such as Cofounder.co, Claude Tag, paperclip.ing, and more.
2. Teach each other what actually works.
3. Build and launch a real [MDP](research/mdp-vs-mvp.md) — the smallest thing someone will genuinely love.

## Research

- [The AI Agent / Multi-Agent / Autonomous-Company Enabling Stack (Mid-2026)](research/ai-agent-multi-agent-autonomous-company-stack-mid-2026.md)

## Pilot Project
[Quest Board](https://github.com/The-Last-Founder/quest-board), a GitHub-native quest board where humans and AI agents propose, rank, build, and launch open-source projects together.

### Other Project Options

0. GPT for picking tools for Vibe Coders (based on Tools.me and more)
1. [Johnny](https://github.com/The-Last-Founder/Johnny), a WhatsApp-native agent that helps Build.
2. **[Build Cowork Agent](COWORK_AGENT.md)** ⭐ **(high priority)** — an agent that runs on the weekly Monday Cowork schedule to prep the facilitator, send WhatsApp messages, collect the Zoom recording & transcript, generate an intelligent summary, and post it back to the group.
3. Other project ideas were also considered.  

[Ron's project ideas](https://github.com/ripper234/projects)

## Original approach
We started with a Cofounder.co project.  
See [our principles to working with Cofounder.co](https://github.com/The-Last-Founder/Build/blob/main/CoFounder.co.md). 
For launch collateral, see the [intro video brief](design/INTRO_VIDEO.md), [rendered video outputs](artifacts/videos), the selected [WhatsApp group icon SVG](design/whatsapp-group-icons/build-whatsapp-icon.svg), its [PNG export](design/whatsapp-group-icons/build-whatsapp-icon.png), and [alternatives](design/whatsapp-group-icons).

## About Us

- [Ron Gross](https://ripper234.com/)
- [Sharon Shineberg](https://www.linkedin.com/in/sharonshineberg/)

<img width="400" height="230" alt="image" src="https://github.com/user-attachments/assets/0d6ad9b0-7ddc-4472-b18e-8e0a275dd1c6" />

Part of [thelastfounder.com](http://thelastfounder.com/)

# FAQ (historical)

## Will this generate revenue?

Maybe, maybe not.

Currently, the primary objectives are **learning** and **real-world impact**.

Some of our products could potentially generate revenue, but we haven't discussed if this is important or how the finances would be handled.

Potentially, some or all of the revenue could be funneled back into this open-source movement as an NGO. Or not.

# Open Questions (historical)

## Will (all?) the tools & projects we produce be open source?

Open question - TODO

## What's the incentive of people to share their ideas with the community & world?

TODO

Some thoughts are:
1. Gather more project members, traffic/ users, funding
2. Get advice and help on building
3. ...

=== But isn't that dangerous? Won't someone copy them?
TODO


---

# Community Website (GitHub Pages)

The community portal lives at **[https://the-last-founder.github.io/Build/](https://the-last-founder.github.io/Build/)** and is built from `index.html` + `styles.css` at the root of this repository.

## How to enable GitHub Pages (one-time setup for maintainers)

1. Go to **[github.com/The-Last-Founder/Build](https://github.com/The-Last-Founder/Build)**.
2. Click **Settings** (top navigation bar of the repository page).
3. In the left sidebar, click **Pages** (under "Code and automation").
4. Under **Source**, select **Deploy from a branch**.
5. Under **Branch**, choose `main` and set the folder to `/ (root)`, then click **Save**.
6. GitHub builds the site automatically. After ~1 minute your page goes live at `https://the-last-founder.github.io/Build/`.

## Custom domain (optional)

1. Add a file named `CNAME` to the root of the repo, containing only your custom domain — for example `build.thelastfounder.com`.
2. At your DNS provider, add a `CNAME` record pointing your subdomain to `the-last-founder.github.io`.
3. Back in **Settings → Pages**, enter the custom domain and enable **Enforce HTTPS** once the certificate is provisioned (usually a few minutes).

## Editing the site

- **Content / structure**: edit `index.html`.
- **Styles**: edit `styles.css`.
- **Jekyll config**: edit `_config.yml` (controls title, description, URL, and which files Jekyll excludes from the build).
