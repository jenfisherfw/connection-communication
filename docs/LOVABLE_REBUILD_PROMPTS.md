# Rebuild Rapport as a fresh Lovable app

This guide rebuilds Rapport as its own standalone web app in Lovable, reusing everything we built: all the content, the design, the rules, and Coach Ari's guardrails. (To add the content to your existing learning platform instead, use `docs/LOVABLE_PROMPTS.md`.)

**What to expect.** Lovable builds web apps. Rapport will run in any browser and can be installed on a phone's home screen like an app. It won't be a native App Store app unless you later add a wrapper (Lovable or a developer can help with that). Native features like scheduled phone reminders work differently on the web, so Prompt 10 offers email reminders instead.

## Step 0: Bring the files into your new Lovable project

1. In Lovable, create a new project (any name, for example "Rapport"). Type just "Hello" as the first message so Lovable creates the starter app, then connect it to GitHub (GitHub button, then **Connect**).
2. Unzip the **rapport-for-lovable.zip** file. It contains two folders: `growth-library` (all content and rules) and `rapport-rebuild` (design, specs, screenshots, icon, legal drafts).
3. On github.com, open your new Lovable project's repository and click into its **public** folder. Click **Add file**, then **Upload files**, drag in **both** folders, and click **Commit changes**. They land in `public/growth-library` and `public/rapport-rebuild`.
4. Keep the `screens` folder handy on your computer too. Several prompts below say to attach screenshots, which you do with the paperclip in Lovable's chat box.

Send the prompts one at a time and check each result before the next.

---

## Prompt 1: Brief, design system, and app shell
Attach `01-home.png`, `07-lesson-cover.png`, and `12-progress.png` from the screens folder.

```
We're building "Rapport", a mobile first, gamified leadership communication coach for people leaders and HR professionals, by Evolution to Revolution Consulting. A few minutes a day: a practice scenario, a reflection, a tip, a weekly micro lesson, an AI coach, and a toolkit, in English, Spanish, and French.

Everything for this app already exists in the repository:
* public/rapport-rebuild/APP_SPEC.md describes every screen and behavior. It is the source of truth for the UI.
* public/rapport-rebuild/brand.json has the exact brand colors, gradients, fonts, and corner radius.
* public/rapport-rebuild/screens/ has screenshots of the original app. The attached images are three of them: match this look closely.
* public/growth-library/ has all the content as JSON (en, es, fr) and its README has the curriculum, scoring, XP, streak, and badge rules. It is the source of truth for behavior.
Read those files now.

Ground rules for the whole build:
1. Never rewrite, shorten, or "improve" content text. Show it exactly as it is in the JSON.
2. Mobile first, designed for a phone width of about 390px, centered with a max width on desktop. Large tap targets, good contrast, accessible.
3. Load content from the JSON files at runtime for the user's language, falling back to English. Do not copy content into the database.
4. Make it installable as a web app (manifest, app icon from public/rapport-rebuild/app-icon.png, theme color #052864).

For this step only:
A. Set up the design system from brand.json: the colors as theme tokens, Fraunces for display headings and quotes, Inter for body text, the gradients, rounded cards on a light gray background, and Feather style icons (lucide-react).
B. Build the app shell with five bottom tabs (Home, Explore, Practice, Progress, Profile) exactly as in APP_SPEC.md, with simple placeholder pages for each, plus a typed content loader for the growth-library JSON by language.
C. Give me a short plan of the pages and database tables for the whole app.
Stop after this step.
```

## Prompt 2: Accounts and onboarding
Attach `17-welcome.png`.

```
Add the backend, accounts, and onboarding, following the Onboarding section of APP_SPEC.md and matching the attached welcome screen.

1. Enable the backend (Lovable Cloud). Users can create an account with email and password, or continue as a guest. For guests, use anonymous sign in if available so their progress is still saved and can be kept when they create an account later.
2. Create a profiles table (name, role, team size, two focus areas, language, reminder time and on/off, curriculum start date, XP, streak, best streak, last active date, micro lesson slide positions) plus tables for completed activities (type, item id, score, XP, completed at), reflections (prompt id, prompt text, body, created at), energy check ins (date, value), and earned badges (badge id, earned at). Turn on row level security everywhere so users only see their own rows.
3. Build the 7 step onboarding exactly as described: welcome (with the English, Español, Français picker), name, role, team size, focus areas (up to two of the 11 skill areas), reminder time, and the optional account step with the terms and privacy line. The curriculum start date is the day they finish onboarding.
4. Send people who have not finished onboarding to the welcome screen; everyone else lands on Home.
```

## Prompt 3: Home, the daily curriculum, scenarios, and reflections
Attach `01-home.png`, `02-home-plan.png`, `05-scenario.png`, `06-scenario-answered.png`, and `16-reflect.png`.

```
Build the Home tab, the scenario player, and reflections, following APP_SPEC.md and the rules in public/growth-library/README.md exactly, matching the attached screenshots.

1. Home: greeting with date, "Week N, Day N · theme", streak and level pills, the Scenario of the Day hero card (with the "next scenario", "all done shows the tip", and weekend states), Today's plan timeline with XP and done states, the energy check in (five emoji, once a day, 10 XP), Ask Coach Ari card, Leader tip card, and the shortcut tiles. Leave the micro lesson card as a placeholder for the next step.
2. The curriculum counts only Monday to Friday from the start date, using curriculum_days.json. Weekends show the rest and catch up state.
3. Scenario page: never reveal scores before the user picks; then show stars, Risky / Solid / Strong, feedback for their pick and for the 3 star choice, a reward card with XP and streak, and a suggested role play.
4. Reflection page with today's prompt, private writing, word count, 25 XP on save, and the last three reflections.
5. Record every completed activity, update XP, streak (weekends never break it), and today's plan.
```

## Prompt 4: Weekly micro lessons
Attach `07-lesson-cover.png`, `08-lesson-example.png`, and `09-lessons-library.png`.

```
Build the weekly micro lessons from micro_lessons.json, following APP_SPEC.md and the README, matching the attached screenshots.

1. A swipeable slide deck with a segmented progress bar, "n/8" counter, and Back and Next buttons. Design each slide kind as described: cover (hero gradient), idea, example (red tinted "Instead of" and green tinted "Try" boxes), check (must be answered to continue; highlight right and wrong and show the explanation), action ("Try it this week", warm tint), takeaway ("Remember", 3 bullets).
2. Save the slide position for resuming. Completing a lesson awards 40 XP and shows the reward card with new badges.
3. Lesson N unlocks in curriculum week N. A Micro lessons library page with "X of 52 complete" and statuses (Done, Continue, This week, Start, locked "Week N") and the six lesson badges.
4. Replace the Home placeholder with the "This week's micro lesson" card.
```

## Prompt 5: Explore, skill areas, and quizzes
Attach `03-explore.png`.

```
Build the Explore tab, skill area pages, and quizzes, following APP_SPEC.md and matching the screenshot.

1. Explore: search across quizzes, scenarios, and role plays; round category shortcuts; a featured quiz card; a Leader toolkit row (placeholder until step 7); "Explore by skill" with mastery bars (300 XP in an area fills the bar); and 1:1 conversation starter cards.
2. Skill area page: hero with icon, title, tagline, and mastery bar, then that area's quizzes, scenarios, and role plays.
3. Quiz page: one question at a time with lettered options, reveal and explanation after each pick, results with score and XP (README formula). A perfect score earns the quiz-ace badge.
```

## Prompt 6: Progress, levels, and badges
Attach `12-progress.png`.

```
Build the Progress tab and the reward system, following the README rules exactly and matching the screenshot.

1. Level card (from levels.json) with XP to the next level, Day streak / Best streak / Activities, a weekly goal of 5 activities with Monday to Sunday dots, skill mastery bars, and the badges grid (earned in color, locked in gray). No leaderboard.
2. Check every badge rule from the README after each completed activity, save new badges, and show them on the reward card with a small celebration. Show a level up message when the level changes.
```

## Prompt 7: Toolkit and the two builders
Attach `10-toolkit.png`, `11-tool.png`, and `15-tone-check.png`.

```
Build the Leader Toolkit, the Change Message Builder, and Tone Check, following APP_SPEC.md exactly and matching the screenshots.

1. Toolkit page from toolkit.json with search and category chips, the two interactive builders pinned at the top, and tool cards. Tool page: tinted header, sections, templates in a light box that keeps line breaks with a Copy button (and the share sheet on phones), and "Tailor this with Ari".
2. Change Message Builder: the six questions with hints and placeholders, the 6 segment meter, the live draft in the exact order and wording in APP_SPEC.md, Polish with Ari, Share or copy, 35 XP once a day.
3. Tone Check: channel and audience pills, the six checks with the exact rules and tips in APP_SPEC.md (including the Spanish and French word lists), "Ask Ari how it will land", 20 XP once a day.
4. Add a clearly commented public/growth-library/custom/toolkit.json, merged into the tool list, so I can add my own tools later.
```

## Prompt 8: Coach Ari and role plays
You need an Anthropic API key. When Lovable asks, add it as a secret named ANTHROPIC_API_KEY in the secure form; never paste it into the chat.
Attach `14-coach.png` and `04-practice.png`.

```
Add Coach Ari and the AI role plays by porting the working edge function in public/growth-library/reference/coach-edge-function.ts. Follow the Coach Ari, Role play, and Practice sections of APP_SPEC.md and match the screenshots.

1. An edge function with the same modes: coach, roleplay (the AI plays the person from roleplays.json using its persona, brief, and opener), and feedback (scores a role play 0 to 100 with strengths, improvements, and one better line, as structured JSON). Use the Anthropic API with the ANTHROPIC_API_KEY secret and the same model. Require a signed in user (guests included). Never expose the key to the browser.
2. Keep the safety design exactly: the GUARDRAILS text appended last to every system prompt, danger and misconduct detection in English, Spanish, and French, the translated safety notes added to replies, and stepping out of a role play if someone may be in danger. Ari must never recommend firing, discipline, or anything against the law or company policy.
3. Reply in the user's language, with their name, role, team size, and focus areas as context.
4. A daily limit of 40 AI requests per user, in a table only the edge function can write.
5. The chat page (greeting, suggestion chips, bold text in replies, the footer note), the Practice tab (role play list, builders, "Rehearse your own situation", this week's scenarios), the role play page (brief, chat, "N more replies to unlock", feedback score card), and connect "Tailor this with Ari", "Polish with Ari", and "Ask Ari how it will land" from step 7.
6. XP: 15 for the first coach chat of the day; role play XP by the README formula. First finished role play earns the roleplay-1 badge.
```

## Prompt 9: Spanish and French

```
Make the entire app work in English, Spanish, and French. Content comes from public/growth-library/{en,es,fr} with English fallback; ids match across languages so progress carries over. Translate every interface label, button, empty state, and message: Spanish with "tú", French with "vous". The language picker is on the welcome screen and in Profile, and Coach Ari replies in the chosen language. Dates, weekday letters, and times follow the language.
```

## Prompt 10: Profile, settings, legal, and account deletion
Attach `13-profile.png`.

```
Build the Profile tab following APP_SPEC.md and matching the screenshot.

1. Name, role, level, and Edit (reopens the onboarding questions); language pills; focus areas and role; account backup status with sign in or sign out; Coach status.
2. Reminders: the web can't schedule phone reminders reliably, so store the reminder preference and send an optional weekday email reminder at the chosen time with a scheduled function. Make it easy to turn off.
3. Privacy policy and Terms of use pages from public/rapport-rebuild/PRIVACY_POLICY.md and TERMS_OF_USE.md, linked from Profile and from the account step.
4. Safety & Support Resources (911, 988, HR and the Employee Assistance Program) as in the spec.
5. Delete account (or "Erase my data" for guests) with a clear confirmation, which permanently deletes the user and all their rows on the server and signs them out. Also "Reset progress", which keeps the profile.
6. The app version at the bottom.
```

## Prompt 11: Final check

```
Review the whole app against public/rapport-rebuild/APP_SPEC.md and public/growth-library/README.md and fix anything that doesn't match: onboarding, the weekday curriculum and weekend states, scoring and XP, streaks, lesson unlocking, every badge rule, Tone Check rules, the Change Message Builder draft order, Coach Ari guardrails, language fallback, row level security on every table, and account deletion. Confirm no content text was changed. Test at phone width and list anything you couldn't verify.
```

---

## Tips
* One prompt at a time. If something is off, describe exactly what you see rather than starting over.
* Attach the matching screenshots each time; Lovable copies a design much more faithfully from images than from words.
* If Lovable proposes a large rewrite of something that works, ask for the smallest change.
* Before launch, finish the legal pages (support email, governing law, lawyer review) and add a support email in Profile.
