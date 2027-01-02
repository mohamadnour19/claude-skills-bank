---
name: client-website-demo-qa
description: Use when building or checking a client website demo, redesign, own-site draft, or designed email — so it renders fully on mobile, in an embedded app view, and from an email inbox, with animation and forms proven working and prices matching the live site, before anything is shown or sent.
---

# Client Website Demo QA

## Build for the phone and the inbox

- Build each prospect demo sent by email as one self-contained file with styles and images embedded, so nothing depends on a separate folder the recipient does not have. A redesign or own-site draft follows the hosting it will actually be served from instead.
- In the email demo copy, make all content visible immediately without JavaScript. Never hide sections behind scroll reveal or fade-in that an email viewer may not run. On a browser page, scroll animation may enhance, but the no-JavaScript and reduced-motion state must still show the final content in full.
- Give colours and backgrounds plain fallbacks so older email viewers still show readable text on the intended background.
- Customise with business-specific generated images and real symbols or icons. Colour blocks with text and no image fail, however tidy. Do not use emojis as icons in client material. Give every customer site a unique design — never a reused layout, colour scheme, or typography. A discreet maker signature in the footer is the only shared element.
- Keep drafts simple and follow the customer's request. Booking buttons, chat widgets, and similar add-ons belong in a draft only when the customer asked or the need is clear, never as standard filler.
- Cross-check every price, service name, opening hour, and contact detail against the business's current live site before showing the demo, and list any mismatch you could not resolve. Never carry prices over from an old repo, an earlier draft, or memory when a live source exists.
- Design mobile first. Stack in one column, let headings wrap, keep tap targets large, and check sticky bars cover no heading at phone width.
- Check every language version as its own page. In right-to-left languages, lock prices, numbers, and phone numbers left-to-right so a price never reads reversed, remove letter-spacing that pulls joined script apart, and recheck every price block on every language page — fixing the first block leaves the others wrong.
- Judge the draft against the price level the client names. Drawn placeholder graphics fail that level however tidy the layout. Real imagery, depth, typography, motion, and complete form fields carry it. Use the business's own real logo where it exists.

## Verify where the live site actually lives

- Establish where the live site is hosted and served from before proposing a publish route. Check the hosting account, DNS, and files the domain serves — a repository is no proof the live site reads it. State the verified serving path, what needs the owner's login or invite, where the customer previews, who owns and pays for the domain, how the site moves onto it, and how email records survive.
- Check the hosting plan before choosing where a preview or live site sits: commercial client work allowed, real storage, and what happens when the free tier ends.

## Prove every requested change is in the version shown

- Keep a written list of every requested change across all rounds and check each in the exact version shown or uploaded. An addition living only in a newer package reads as forgotten.
- Verify each item in the live or preview page itself before reporting it done, not in a summary of the work.
- Sweep the whole scope the user names. "The whole site" means every page and language version, navigation, footer, language switcher, and favicon included. Separate three claims: the favicon file is live, a search result still shows its cached old icon, and a business profile still shows a default logo. Fixing one proves nothing about the others.
- Prove an uploaded package on the live URLs, not the file list. Set readable file permissions inside archives, merge overlapping packages or state the upload order, open every changed live URL, confirm new content, and remove temporary archives.
- Check service logic against how the service is actually bought. A one-time service must not sit inside a recurring-visits tool, a per-area quote must not ask for hours, and each service needs its own price path in the form.
- Count repeated claims. A benefit mentioned in every section reads as filler; keep it where it decides the purchase and report the before/after count.
- Verify any stored photo before using it as a person — a profile file can hold a logo. Open it and check resolution against display size.

## Check before approval

- Open the exact file the recipient will get, at narrow phone width: sideways scrolling, clipped headings, overlapping bars, unreadable text.
- Open or simulate with JavaScript disabled and confirm every section is present and readable, with no blank areas.
- Check every image renders from the embedded copy and that phone numbers and links point where the demo claims.
- Present the demo as an openable in-app page for approval before sending, even when the client copy is an attachment. Show a simple first draft early when direction needs approval before a long build.
- Walk the page as a first-time customer. A key page reachable only from a small menu link is effectively hidden; give it a visible hero button and a home-page section, then check stacked calls to action do not look duplicated.
- Check social artwork in the platform crop after upload, not only as a file. Keep text inside the surviving centre band and clear of the profile picture.
- Fix every defect found and recheck the fixed file before asking for approval. Do not rely on the user to discover rendering problems. If a visual check was not possible, say so plainly instead of presenting code checks as proof.
- Check the exact surface the user or client will see. Embedded in an app, window scroll may never fire, so scroll animation can stay frozen there while a full-page test passes.
- Prefer continuous CSS animation for ambient motion, so it moves without scroll or JavaScript, and never let it hide content. Never repeat the same moving marquee band across drafts — a motif on every site reads as a template.
- Prove ambient animation moves with screenshots at several real time points, for example 0, 4, and 8 seconds, without scrolling. Virtual-time screenshot modes can freeze CSS animation and make a working page look still.

## Scroll animation: open it and scroll it yourself

- Open the page and scroll through every animated section before claiming it works. Code that looks right is not proof.
- Inspect the pinned scene at roughly 0, 25, 50, 75, and 100 percent of its scroll range at phone width, forward and backward. It stays pinned, releases at the right point, retraces without lag or jumps, and the picture itself visibly changes — not only the caption. Check each stage's text against its image and the longest heading for clipping.
- Never write that the animation pins correctly or is finished based on code inspection alone.

## Performance is part of the design check

- Measure load and animation smoothness on a phone before delivery, and again after adding images, galleries, maps, or scroll effects.
- Fix performance without changing design or prices: compress and resize images to the size shown, lazy-load below-the-fold media and maps, pause animation outside the viewport. Report before/after numbers instead of claiming it feels faster.
- Confirm the optimised version can actually reach the live domain before promising the fix.

## Mobile overflow traps

- A wide track, a plain `1fr` grid column, or a long unbroken word makes the column wider than the phone. Use `minmax(0,1fr)` columns, `min-width:0` on grid children, hyphenation for long headings, tracks locked in `overflow-x:clip` at `max-width:100%`, clip on html and body, and `-webkit-text-size-adjust:100%`. Prove it measured: scroll width no wider than the viewport at 360 and 390 px.
- Inline `font-size` styles beat mobile stylesheet rules. Avoid inline font sizes, or the mobile reduction silently never applies.
- Wide letter-spacing on small labels can make one line wider than the screen. Measure the longest label at 390 px.

## Forms and designed email

- Match every form field to the offer model. Fixed prices need no budget question, which confuses visitors into thinking the price is negotiable.
- Test every form by submitting it. The message must reach the business inbox through a backend endpoint or form service, with a visible confirmation. Never ship a form that opens the visitor's mail app through a mailto link, and never call a visual-only form finished.
- With a chat widget open on a phone, the page behind must lock so only the messages scroll, keyboard up, and closing must restore the exact scroll position. Test that on the live page.
- Design both form emails to the same standard as the site: the enquiry the business receives and the automatic reply the visitor receives, both with the business logo and design. Test both inboxes with a real submission.
- Check the sender the visitor actually sees, From and Reply-To and their domain, not only the display name. Plan sending from the customer's own domain with SPF, DKIM, and DMARC verified. Never send as their mailbox-provider address from your server.
- Test the reply path, not only the first mail. The customer's reply must reach the visitor in the same thread from the address the visitor already saw.
- Build designed HTML email for email clients, not browsers: table layout, inline styles, maximum width near 600 px, plain colour fallbacks, alt text, no JavaScript.
- Send a test of the designed email and view the received message at phone width before calling it done.

## Send and follow up

- Show the exact recipient list, message text, and attached demo version, and send only after approval.
- Treat the sender address as its own explicit decision, shown prominently with the draft. Approving the words is not approving a new sender the client does not recognise.
- Flag any uncertain email address before sending and keep it out of the first batch until verified.
- In any guide that asks a client to buy or set up something, state the true price over time and every step the client must still do. Never promise "nothing more to do" when there is.
- Before any retry of a send reported failed or blocked, check Sent for every recipient first. A failed report does not prove nothing went out, and retrying blind sends duplicates. Resend only what is missing from Sent.
- After sending, watch for bounces and replies and report them distinctly. Before reporting "no reply yet", check the inbox and what was already reported elsewhere.
- Respect a parked send exactly. When the user says wait until a named day, send nothing before then, and check for newer mail from the client before the scheduled send.
- Mention an agreed price at most once in a customer email.

## Checklist

- [ ] Exact recipient file opened at phone width, no clipping or sideways scroll
- [ ] Content fully visible with JavaScript disabled
- [ ] Prices and details cross-checked against the live site
- [ ] Every language version checked, prices readable in RTL
- [ ] Animation scrolled through personally, pinned scenes inspected both ways
- [ ] Forms submitted for real, both emails received and designed
- [ ] Reply path tested in the same thread
- [ ] Sender address shown and approved separately from the text
- [ ] Sent checked before any retry, no duplicates
