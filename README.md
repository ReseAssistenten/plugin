# ReseAssistenten

Trip planning, SAS award flights and EuroBonus for your AI agent via MCP.

ReseAssistenten connects Claude via MCP to your own ReseAssistenten account for trip planning, SAS award flights and EuroBonus. Claude can manage your trips, bookings and travel documents, search SAS award flights in Europe and on Longhaul routes, watch a route for award seats, check that a trip is in order with Resekontroll and follow your EuroBonus status, with exactly the permissions you have on the web. Access uses OAuth with login and consent on ReseAssistenten. MCP access is included in Premium, at no extra cost. Free accounts have no MCP access.

## Example questions

- "Are there any SAS award seats in Business from Stockholm to Tokyo in March?"
- "Watch Copenhagen to New York in Plus for the first two weeks of June and tell me when seats open."
- "Is my trip to Lisbon in order? What do I still need to do before I leave?"
- "How many level points do I need for EuroBonus Gold, and how can I close the gap this year?"
- "Add my new booking to the trip to Bangkok."

## What you need

- A ReseAssistenten account with Premium. MCP access is part of Premium.
- Claude, or another AI assistant that supports remote MCP servers with OAuth.

## How it connects

The plugin bundles guided skills and a connector to the hosted ReseAssistenten MCP server.

- On first use your browser opens the ReseAssistenten login and consent page (OAuth).
- You choose the permission levels on the consent page: read, write, delete and share.
  Booking references and document details stay hidden unless you turn them on in your
  ReseAssistenten account.
- Data flows only between Claude and ReseAssistenten. The plugin has no analytics and
  makes no third-party calls.
- Purchases are never available through the connector.

## Skills

- **award-trip-planning**: search award availability, check that it is fresh and summarise bookable options with links.
- **award-watch**: create or adjust award seat watches for a route.
- **resekontroll**: review a trip and turn what is missing into a prioritised action list.
- **eurobonus-coach**: read your level point progress and build a plan to the next tier.
- **add-booking**: add a booking to a trip, from the booking reference first or entered by hand.
- **destination-guide**: get the travel guide for a destination and ideas for what to see nearby.

Slash commands ship from the server as MCP prompts (`/award`, `/trip-check`, `/eurobonus`,
`/watch`, `/trips`), so they work in any MCP client.

## What the server's tools can do

Besides reading your travel data, some tools change things or reach other people. Each of
them needs a permission you tick on the consent page (write, delete or share, all off by
default), and every delete or share action asks for your explicit yes in the conversation
before anything happens.

- **Send:** invite a person to a trip by email (`invite_trip_share`), send a message to
  the trip's co-travellers (`notify_travellers`), offer a trip to another traveller or ask
  its owner for it (`offer_trip_transfer`, `request_trip_transfer`), open or comment on a
  support ticket with the ReseAssistenten team (`create_support_ticket`,
  `comment_support_ticket`) and send a problem report to the operators (`report_issue`).
- **Publish:** create, change, switch on or off and replace a public link to a trip that
  anyone with the link can open (`create_public_link`, `update_public_link`,
  `toggle_public_link`, `regenerate_public_link`).
- **Delete:** delete trips and bookings (kept in the trash for 7 days and restorable with
  `restore_deleted`), travel documents, saved travellers, loyalty numbers, purchase log
  entries and award watches; detach a booking or a traveller from a trip, remove a
  destination and merge two saved travellers into one.
- **Change access:** change what an invited person can see (`update_trip_share`), revoke a
  share (`revoke_trip_share`) and hand over or take over ownership of a trip
  (`offer_trip_transfer`, `accept_trip_transfer`, `decline_trip_transfer`,
  `approve_trip_transfer_request`).
- **Pay:** no tool takes a payment or buys anything. The purchase log (Köplogg) only
  records purchases you made elsewhere, so you can follow the points they earn.

## Not professional advice

ReseAssistenten gives general travel information. It is not professional advice.

- **Passports, visas and entry rules** (Resekontroll and entry requirements) are general information, not professional immigration or legal advice. Always confirm the rules with the destination's embassy or official authority and your airline before you travel.
- **Card suggestions** (EuroBonus coach and card recommendations) are general information, not professional financial or credit advice. Fees, interest and approval depend on the card issuer and your own situation; read the issuer's terms before you apply.

## Support and policies

Help, the privacy policy and the terms are linked from the plugin's directory listing.

## License

MIT
