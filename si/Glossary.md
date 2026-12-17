

<!--
HOW TO ADD A NEW TERM
1. Copy the block below and paste it in alphabetical position.
2. Replace TERM and the text. Keep the "## " at the start of the heading.
3. Add a link for it in the Index list (format: [[Glossary#TERM|TERM]]).

## TERM
One-line definition.
- Detail: ...
-->

**Index:**
* [[Glossary#Ethernet|Ethernet]] 
* [[Glossary#FC / FGW|FC / FGW]]
* [[Glossary#FTTC|FTTC]] 
* [[Glossary#FTTP|FTTP]] 
* [[Glossary#MSW|MSW]] 
* [[Glossary#NAD|NAD]]
* [[Glossary#SoGEA|SoGEA]] 
* [[Glossary#SubTenant|SubTenant]] 
* [[Glossary#Supplier|Supplier]] 
* [[Glossary#Tenant|Tenant]] 
* [[Glossary#UPRN|UPRN]]

---

## Ethernet
In UK telecoms and billing, "Ethernet" usually means a dedicated fibre line for a business, also called an Ethernet leased line or Dedicated Internet Access (DIA). It is a business product, not a consumer one.
- What it is: A dedicated, point-to-point fibre circuit from the customer's premises to the provider's network. The bandwidth is reserved for that one customer and is not shared or contended with neighbours.
- Speeds: Typically 10 Mbps to 10 Gbps (and above on request), usually symmetric, so upload equals download.
- SLA: Contractual uptime, fast-fix repair commitments and proactive monitoring.
- Openreach product: EAD (Ethernet Access Direct), plus variants such as EAD LA for backhaul. Some low-speed circuits are still delivered over copper (EFM), but fibre is the norm.
- Typical commercial terms: One-off installation (often with excess construction charges), a minimum term (commonly 36 months), and pricing by bandwidth and distance band.

## FC / FGW
Fibre Cafe (FC) is used interchangeably with Fibre Gateway (FGW), the API/proxy.

## FTTC
Fibre To The Cabinet.
- What: Fibre runs from the exchange to the green street cabinet. The last stretch to the property (typically a few hundred metres) uses the existing copper telephone line.
- Tech: VDSL2.
- Speeds: Typically up to ~80 Mbps down / ~20 Mbps up. It degrades with the copper length between cabinet and home.
- Openreach product: GEA-FTTC (Generic Ethernet Access).
- Marketing: Often sold as "Superfast".

## FTTP
Fibre To The Premises.
- What: Fibre runs all the way into the property, ending at an ONT (Optical Network Terminal) on the wall. There is no copper in the access path.
- Tech: GPON (and XGS-PON for faster tiers).
- Speeds: 100 Mbps to 1 Gbps+ is common, and Openreach offers up to ~1.8 Gbps. Speed does not depend on distance from the cabinet.
- Naming: Often interchangeable with FTTH (Fibre To The Home). The UK mostly says FTTP, since it also covers business premises.
- Marketing: "Full fibre", "Ultrafast" or "Gigabit".

## MSW
Mock Service Worker: a library that intercepts real outgoing HTTP, GraphQL, WebSocket and SSE traffic at the network level and returns mocked responses.
- How: In the browser it uses a Service Worker; in Node.js it hooks into the socket layer.
- Reuse: The same handlers can be reused across Vitest/Jest, Storybook, local `next dev` and Playwright.
- Link: [mswjs.io](https://mswjs.io/)

## NAD 
 National Address Database key
 -  This is BT Openreach's own address identifier, and FC also accepts it as an address type. UPRN is the national standard; NAD is specific to BT.
## SoGEA
Single Order Generic Ethernet Access.
- What: FTTC broadband without a voice line, so there is no phone line rental. The access technology is still VDSL2 over copper from the cabinet, so the speed profile is the same as FTTC.
- Why it exists: Traditionally FTTC needed two orders: a voice line (WLR/PSTN) plus the GEA-FTTC broadband on top. SoGEA collapses that into one order for broadband only ("single order").
- Context: It came about because of the PSTN (analogue phone network) retirement. Voice moves to VoIP over the broadband connection instead.
- Variant: SoGfast is the equivalent for G.fast (faster copper-based service).

## SubTenant
The customer of a tenant (e.g. John Smith).

## Supplier
A business that provides the infrastructure (e.g. fibre connection) that makes it
- TODO: finish this definition (the original text was cut off after "makes it").

## Tenant
A business (Internet Service Provider) that acquires capital by selling broadband services.

## UPRN 
Unique Property Reference Number
- The UK's official, permanent ID for a single addressable location, such as a house, a flat or a business unit. Councils assign it and Ordnance Survey publishes it through AddressBase. It is up to 12 digits long, e.g. 10091856330. One property keeps the same UPRN for its whole life, even if its postal address text changes. In this portal it is one way to identify an address for FC calls (address: { id: "<uprn>", type: "UPRN" }). It is preferred over free-text addresses because it is unambiguous across suppliers.