# Junseok Kim

I'm Junseok Kim, a sales executive at a Korean elevator-parts company who taught himself to build AI tools. I'm not a software engineer by training: I started by building Power BI dashboards, then added AI analysis and a vision pipeline that reads incoming purchase orders, and now ship my own apps.

My main open-source project is [Phosphor](https://github.com/nirvanasangsara-AI/phosphor-hud), a macOS heads-up display that tracks usage limits and reset times across Grok and other AI models in one place, so heavy users know what they can run right now. I maintain it in the open, with public releases and an issue tracker where people can report problems or request support for new services.

I run several Grok Bot agents every day for sales operations, bid monitoring, finance summaries, and internal automation, and I build tools on top of that workflow. With early access to Grok Ultra and new Grok Bot features, I would ship first-class Grok support in Phosphor, publish practical agent workflows for non-engineers, and send detailed feedback from real business use.

## Open source and public projects

### [Phosphor](https://github.com/nirvanasangsara-AI/phosphor-hud)

Phosphor sits in the macOS menu bar and shows usage limits, burn rate, time to reset, subscription cost comparisons, and GitHub pull-request pace in one small panel. It estimates when a quota will run out.

It includes 30 providers, among them Grok CLI and Grok Bot as separate entries, and detects the ones you've used. It reads usage information that the official apps and CLIs already store locally, or provider APIs using your own keys. It does not scrape cookies or sessions. The macOS app is written in Swift and released under the MIT license. Public [GitHub Releases](https://github.com/nirvanasangsara-AI/phosphor-hud/releases/tag/v0.4.37) include macOS, Windows, and Android builds.

### [NRC Volt Sync](https://github.com/nirvanasangsara-AI/nrc-volt-sync)

A free, local, MIT-licensed beta tool that gets Apple Watch and Apple Health runs into Nike Run Club. Nike has no public import API, so the project writes validated Garmin FIT files and uses the Garmin–Nike connection, with or without Strava. An iPhone HealthKit companion reads workouts directly from Apple Health. The tool stores credentials and workout files on the user's machine and sends workouts only to the services the user connects. It does not invent GPS, heart rate, or cadence when a source does not have them.

### [Departure Desk](https://github.com/nirvanasangsara-AI/departure-desk-builderday)

A prototype built at Seoul Builder Day in December 2026. It helps with leaving for an appointment, getting there, and arriving, and uses Supabase to sync changes between browser tabs. The [public preview](https://parking-ocr-departure-desk-builderday.nirvana-sangsara.workers.dev/) uses fictional venues and schedules.

### [reBot B601-RS Console](https://github.com/nirvanasangsara-AI/rebot-b601-rs-console)

A team project for demonstrating a single robotic arm and checking the equipment. There is a [3D simulation](https://nirvanasangsara-ai.github.io/rebot-b601-rs-console/) that runs in the browser. Operation with the physical arm is still being tested.

## Things I've built

These projects are in private or local repositories.

### Inside the company

I build internal software for a Korean elevator-parts company, covering sales, bidding, design, and inspection.

- **Bid intelligence.** An internal dashboard that follows Korean elevator tenders and awards from official public-notice sources. The sales team can see what is out and who won without checking each board by hand. Collection jobs run on a Mac mini.
- **Government support.** An internal system that collects government support programs, makes them searchable, and helps draft applications.
- **Sales platform.** An internal sales platform with goals, activity records, and maps, along with SalesSync, which prepares sales information for voice assistance.
- **Inspection and stock.** An internal system that connects orders, inspection, inventory, and outbound shipments.
- **Parametric elevator design.** A prototype web 3D tool for generating and checking elevator designs against official safety standards.
- **Vibration and noise.** An internal system for analyzing elevator vibration and noise measurements, with AI-assisted diagnosis.
- **AI Hub.** An internal directory of the company's AI services with an API-cost dashboard.
- **Order entry.** A system that reads incoming purchase orders and enters order data into the company's accounting system. Orders without enough supporting information are held for review.
- **Industry map.** An internal map of people and companies in the elevator industry, with business-card records.
- **Assets, after-sales, and site risk.** Internal tools for tracking equipment and tool assignments, managing after-sales requests, and a customer portal for quotes, after-sales inquiries, and documents. Another tool estimates site risks from rainfall and other weather data.

### Personal projects

- **Floating schedule app.** A private macOS menu-bar and floating calendar (shortcut Option-Command-K). It reads calendars on my Mac, including Exchange, Google, and iCloud, as well as birthdays. It has not been publicly released.
- **Ara.** A personal project for a real-time 3D avatar. Still in progress.
- **Even Realities glasses.** An app for Even Realities AR glasses, which I am still developing.

## How I build with Grok

I use several specialized Grok Bots for company automation, bidding research, Mac maintenance, and personal projects. I also use Codex and Claude for coding. Switching between those tools made it hard to keep track of every usage limit, which is why I started Phosphor.

## Contact

- X: [@JunseokK39053](https://x.com/JunseokK39053)
- GitHub: [nirvanasangsara-AI](https://github.com/nirvanasangsara-AI)
