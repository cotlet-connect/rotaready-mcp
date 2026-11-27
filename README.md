# Rotaready API integration and MCP server: connect Rotaready to ChatGPT, Claude and any AI agent

**Rotaready API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Rotaready account.** Rotaready (Rotaready Evo, The Access Group) has no official MCP server and no ChatGPT or Claude app; its API is given out on request through your account manager (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Rotaready account to any AI agent, so you ask in plain words and the AI helps you compare wage cost with budget by site, clear timesheets, export tronc and see who changed a rota after submission.

## What you can ask

> Which of my sites went over their wage cost percentage last week, by how much, and on which days?

> List attendance records that do not match the rota this week, approve the clean timesheets after my OK, and export the signed-off hours for payroll.

> Export this month's tronc data as a CSV and list any employee whose share looks unusual.

> List pending holiday requests for the next 6 weeks, who else is off those days, and each person's unused days.

> For last week, compare the forecast sales and hours with the real ones by site and day and tell me where the forecast was off most.

## What owners, general managers and area managers of UK restaurants, bars, cafes and hotels ask their AI to do in Rotaready

From owners, general managers and area managers of UK restaurants, bars, cafes and hotels' posts on Reddit, forums, review sites and the Rotaready help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Wage cost against budget by site | "Which of my sites went over their wage cost percentage last week, by how much, and on which days?" | Weekly |
| Approve timesheets and send hours to payroll | "List attendance records that do not match the rota this week, approve the clean timesheets after my OK, and export the signed-off hours for payroll." | Weekly |
| Export tronc and tips for payroll | "Export this month's tronc data as a CSV and list any employee whose share looks unusual." | Monthly |
| Holiday requests and balances | "List pending holiday requests for the next 6 weeks, who else is off those days, and each person's unused days." | Weekly |
| Forecast against what happened | "For last week, compare the forecast sales and hours with the real ones by site and day and tell me where the forecast was off most." | Weekly |
| Who changed the rota after it was submitted | "Which rotas were reopened or changed after submission this week, by whom and when?" | When you ask |
| Approve staff requests in one pass | "List all pending approval requests (holiday, shift changes, new starters) and tell me which ones I can approve without causing a gap." | Daily |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Rotaready API

Rotaready has an API that partners use with a Client ID, Client Secret and Company ID, but it has no public docs and no self-serve key; Access says to ask your account manager or customer success manager (checked 26 Nov 2026). With Cotlet.dev you build your own Rotaready API: show your AI agent a job once in your signed-in Rotaready account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/rotaready

Endpoints you can build in a few minutes (none of them exists until you build it):

- `wage-cost-vs-budget`: Wage cost percentage against budget by site and day
- `pending-requests`: Holiday and shift requests waiting for approval, with any gap
- `tronc-export`: Tronc data for the month as rows for payroll
- `approve-timesheets`: Approve the clean timesheets after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/wage-cost-vs-budget`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Rotaready tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"rotaready":{"command":"uvx","args":["rotaready-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t rotaready-mcp .
docker run -i --rm -e COTLET_API_KEY rotaready-mcp
```

Tools: `rotaready_guide`, `rotaready_status`, `rotaready_open`, `rotaready_read`, `rotaready_click`, `rotaready_type`, `rotaready_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install rotaready-mcp        # or run it once: uvx rotaready-mcp connect
rotaready-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 rotaready_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 rotaready_agent.py status    # is Rotaready ready in your Cotlet.dev account
python3 rotaready_agent.py guide     # Rotaready screens and sign-in link
python3 rotaready_agent.py read      # open Rotaready, read the page, close the browser
python3 rotaready_agent.py tools     # list Cotlet.dev tools
python3 rotaready_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from Rotaready users

**Does Rotaready have an API?**

Rotaready has an API that partners use with a Client ID, Client Secret and Company ID, but it has no public docs and no self-serve key; Access says to ask your account manager or customer success manager (checked 26 Nov 2026). With Cotlet.dev you build your own Rotaready API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/rotaready

**How do I connect Rotaready to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Rotaready once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Rotaready API key.

**Is there a way to use Claude with Rotaready?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Rotaready account.

**Is there a Rotaready MCP server?**

Rotaready has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Rotaready account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Rotaready have an API or an MCP server I can use without a developer?**

Rotaready has no official MCP server that we could find on 26 Nov 2026. Its API is not open: Access says to ask your account manager or customer success manager. Cotlet.dev works in your own Rotaready screens without a key.

**Can ChatGPT or Claude check my wage cost in Rotaready every week?**

Yes. Cotlet.dev reads the cost control and financial report screens in your account and returns the numbers as Rotaready shows them.

## Find it on

- [Rotaready on Cotlet.dev](https://cotlet.dev/integrations/mcp/rotaready?utm_source=github&utm_medium=readme&utm_campaign=rotaready&utm_content=find)
- [PyPI package rotaready-mcp](https://pypi.org/project/rotaready-mcp/)
- [Odel](https://odel.app/modules/cotlet/rotaready)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/rotaready/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/rotaready?utm_source=github&utm_medium=readme&utm_campaign=rotaready

Start free: https://cotlet.dev/signup?app=rotaready&utm_source=github&utm_medium=readme&utm_campaign=rotaready
