## Hi, I'm Pedro Gómez 👋

Technical lead and solutions architect based in Madrid, Spain (CET). I have 30+ years of building and delivering software for international clients, and I now focus on **production-grade Generative and Agentic AI**.

> Most of my recent code is in **private repositories**: my commercial products and client work. Below is a summary of what I build. I'm happy to walk you through the code and architecture in a call.

### What I'm building

**Involy: agentic invoicing platform** ([involy.es](https://www.involy.es))

An invoicing platform that takes the friction out of invoicing for freelancers and small and medium businesses, while keeping them compliant with Spain's electronic-invoicing regulations. Users just say what they need, typed in natural language or dictated, for example "send last month's invoice to ACME", "mark April's as paid" or "rectify invoice X". Involy takes care of the rest.

An agentic architecture covers the different parts of the invoicing process: invoice creation, client management, reporting, compliance with the Spanish Tax Agency, and general help for the user.
- Each agent has tools over the platform's capabilities, plus guardrails that keep behaviour safe and compliant.
- Prompt and model changes are tested by hand before release, with the help of an audit table that logs the agents' conversations and their cost.
- Prompt caching for token efficiency, and routing across multiple LLM providers by cost and task fit.
- Integrations: REST API, Stripe, and the Spanish Tax Agency (AEAT) SOAP web services.

**Pulse: smart energy monitor for solar self-consumption**

A touch-screen device that helps households with Huawei solar installations, both individual and shared (community) ones, cut their electricity bill. Solar installers sell it to their customers, optionally under the installer's own brand.
- **Profiles the home's electricity consumption** across the off-peak, standard and peak tariff periods. The user can then decide, based on their own data, when to consume and which tariff suits their profile.
- **Compares that profile with electricity tariffs continuously.** It checks the user's consumption against the tariffs of the main electricity companies, and alerts the user when a better tariff appears, with an estimate of the saving.
- Also:
  - shows the live energy balance (consumption, solar production, energy exported to the grid)
  - works out each home's share of the solar production in shared installations
  - tracks the month's electricity costs
  - alerts the user before consumption exceeds the contracted power
  - charges plug-in home batteries from surplus solar without connecting directly to the inverter, which makes home batteries more cost-effective (under construction)
- Built on embedded hardware with a 5" touch screen, in C++ with Arduino and LVGL. It reads data from the Huawei FusionSolar API and a home energy meter over WiFi, and updates itself over the Internet.

### Stack

`Ruby on Rails` · `Ruby` · `RubyLLM` · `Anthropic Claude` · `Python` · `C++` · `Arduino` · `LVGL` · `REST` · `Stripe` · `RSpec`

### Background

Before AI, I spent more than 20 years leading engineering teams and delivery in consultancies (AMS, CGI, Palimpsesto Technologies). I worked on telecom billing systems, pharma platforms and public-sector CMSs across Spain, Portugal and Germany, and on EU-funded R&D projects.

### Contact

💼 [LinkedIn](https://www.linkedin.com/in/pedrogomezgonzalez/) · 🌐 [intellizy.es](https://www.intellizy.es)
