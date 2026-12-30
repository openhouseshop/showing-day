# Showing Day (prototype 0.4)

Plans a day of showings: best order, timed itinerary, map, and a client page with directions and notes.

## Put it on your phone

1. In GitHub (account openhouseshop), create a new public repository named `showing-day`.
2. Choose Add file, then Upload files. Upload the files in this folder, not the folder itself. Commit.
3. Go to Settings, then Pages. Deploy from a branch: main, / (root). Save.
4. Wait 1 to 5 minutes, then open https://openhouseshop.github.io/showing-day/ on your phone.
5. iPhone: Share, then Add to Home Screen. Android: menu, then Install app.

## Two ways to add homes

- On the phone: type or paste addresses, one per line.
- On a computer: open the same address, import an MLS file, plan the day, then use Send, Send to my phone.
- iPhone Home Screen app: copy that link and paste it into the address box in the app.

## Good to know

- Drive times are estimates from distance, not live traffic. You can type over any of them.
- Address lookup and map tiles use the cma-photos Worker. Lookup covers Massachusetts only.
- If the Worker's ENFORCE setting is turned on, lookup here will stop until a subscription email is added to this app.
- The day is saved on the agent's phone. Client notes are saved on the client's phone.
- The itinerary travels inside the client link itself, so nothing is stored on a server. Anyone with the link can read it.
- The Send to my phone link includes private notes. Do not send it to clients.
- When updating, upload the changed files and change the cache name in sw.js.
