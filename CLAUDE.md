# Rules for anyone editing this site (people and AI sessions)

1. **Always `git pull` before editing `index.html`, and again right before you commit.**
   More than one session edits this file. Editing an old copy and pushing it deletes other people's work.
2. **Never remove the `#/sell` page** (`function pgSell` and the route `sell:pgSell` in `var map={...}`).
   It is the shop landing page linked in every StylePlay invitation (Instagram DMs, emails, posts).
   The menu item "Sell with us" also points to it. If it disappears, every invitation link breaks.
   An hourly check in StylePlay AI HQ alerts the founder when it is missing.
3. StylePlay accepts every fashion category used to build a look: clothing, shoes, bags, hats, jewelry and accessories. Do not write "clothing shops only".
4. **Every new button and card must react when tapped.** Most StylePlay customers use phones and iPads, which have no mouse, so hover-only effects are invisible to them. The motion layer at the end of `index.html` (`<style id="mo-css">` and the script after it) already gives tap bounce, selection pop, scroll reveal and more to the usual classes (`.btn`, `.cd`, `.sfc`, `[data-a]` buttons). Reuse those classes for new controls instead of building plain static ones.
5. **No emojis anywhere on the site** (buttons, headings, messages, translations). The founder does not want them.
6. **Look photos must look like Xiaohongshu / Pinterest fashion posts:** finished, styled photos with a model posing with attitude. Not plain catalog or studio shots. AI-made look photos carry the faint label "ภาพประกอบ AI".
7. **Never remove or weaken the motion layer** (`mo-css`, the `mo-` classes and the script that goes with them). The admin pages are left without it on purpose; keep it that way.
