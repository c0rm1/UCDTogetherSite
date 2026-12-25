# UCDTogether

A week view of society events at UCD, set against your own timetable, so you can see what you can actually make.

**Status: prototype.** It's one React component with made-up events and a made-up timetable. There's no server, no accounts and no real data yet.

## What the prototype does

- Shows the week's events next to your classes.
- Filters by society, type of event, location and how many people are going.
- Finds events that fit around your timetable, or the ones that clash with it.
- Lets you say you're going, and remembers it in your browser.

All of it is in the file called `Site Prototype`.

## What's next

**First, make it run**

- [ ] Turn it into a proper project. *Done when* `npm install && npm run dev` opens it from a clean clone. Today it's a single file with no `package.json`.
- [ ] Fix the logo. It points to a file path that only existed on the machine it was made on.
- [ ] Put it online. *Done when* there's a link at the top of this page.
- [ ] Split the component up, and test the timetable clash check. It's the part people would rely on.

**Then, make it real**

- [ ] Choose the back end, then design the tables for users, societies, events and RSVPs.
- [ ] Sign-in, with an RSVP that's saved to the server and respects the event's capacity.
- [ ] Let a society add and edit its own events, and nobody else's.
- [ ] Import a real timetable from a calendar file.
- [ ] Write down what's stored about people and how they delete it, before anyone signs up.

**Then, find out if it's useful**

- [ ] Get two societies to list a real week of events and see who turns up.
- [ ] Check it with a keyboard, a screen reader and a phone.
