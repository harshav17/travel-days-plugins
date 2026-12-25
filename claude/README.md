# Travel Days for Claude

[Travel Days](https://travel.v17.in) keeps your trips in one place: each day, what you plan to do, and what you have booked. This plugin connects Claude to your account and teaches it four things:

- **Read and plan a day.** Ask what is planned, or get a route built around what you have booked. Claude saves ideas to your trip when you ask.
- **Start from what you've booked.** If you are already planning a trip, Claude can find your flight and hotel confirmations and suggest a trip to hold them. It asks before searching your email and before creating anything.
- **File booking emails.** Ask Claude to save a flight, hotel, train or ticket confirmation to your trip. It matches the email to a trip by dates and place, forwards the original to the booking it confirms, and asks you when the match is unclear. When a booking changes, the newer email becomes its latest version.
- **Write a trip journal.** Claude interviews you, then turns your memories and trip photos into a private journal. It never publishes it.

## Try it

- "What's on the first day of my Lisbon trip?"
- "Plan Saturday afternoon in Lisbon around our dinner booking."
- "Look through my email for travel I've booked and suggest a trip."
- "Find my hotel confirmation for Lisbon and attach it to the trip."
- "Help me write a journal of our Lisbon trip."
- "When you see a booking email for one of my trips, attach it to that trip in Travel Days."

## What you need

A Travel Days account, connected with permission to make changes. To find or file emails, Claude also needs access to your email, through a connector such as Gmail. To file them, that connector must be able to forward mail, or you can forward them yourself. Only a trip's owner can add tickets to it.

## What it sends

The plugin connects only to `https://travel.v17.in/mcp` and runs no code on your computer. When Claude creates or changes a trip, it sends the details you agreed to, such as dates, stops and bookings. When you ask for help with a journal, it reads and saves your own private journal for that trip. When Claude files an email, it forwards that email, with its attachments, from your own mail account to a private Travel Days address for that booking, ending in `mail.travel.v17.in`. Your mail app may ask you to approve it first. Resend, the service that receives mail for Travel Days, keeps its own copy for up to 30 days. Where file tickets are available, Claude can also send a PDF or image ticket. Travel Days never connects to your inbox. A saved ticket is visible only to the trip's owner until they share it. Claude can add tickets but cannot open them.

It cannot make or cancel bookings with a hotel, airline or other provider, or change who can see a trip.

[Privacy](https://travel.v17.in/privacy) · [Support](https://travel.v17.in/support)
