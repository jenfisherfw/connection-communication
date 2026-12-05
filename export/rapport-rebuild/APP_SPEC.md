# Rapport app specification

How the original Rapport app looks and behaves, screen by screen, for rebuilding it. The content and the curriculum, scoring, XP, streak, and badge rules are in `../growth-library/README.md`. Brand colors, fonts, and gradients are in `brand.json`. Screenshots of every screen are in `screens/`.

Rapport is a mobile first, gamified leadership communication coach for people leaders and HR professionals. A few minutes a day: a scenario, a reflection, a tip, a weekly micro lesson, an AI coach, and a toolkit. English, Spanish, and French.

## Navigation
Five bottom tabs: **Home**, **Explore**, **Practice**, **Progress**, **Profile**. The active tab has a short navy bar above its icon. Other screens (scenario, lesson, quiz, role play, reflection, coach, toolkit, tool, builders, legal pages) open on top with a back arrow.

## Onboarding (first launch)
1. **Welcome** (`screens/17-welcome.png`): full screen welcome gradient, language pills at the top (English, Español, Français), app icon, "RAPPORT", "Lead with connection.", "Build the conversations that build great teams. A few minutes a day of real scenarios, AI practice, and coaching.", three perks with icons (Daily scenarios from real workplace moments; Rehearse hard conversations with an AI partner; Earn XP, streaks, and badges as you grow), a **Get started** button, and "I already have an account".
2. **Name**: "What should we call you?" (first name).
3. **Role**: People Manager, HR or People Ops, Executive or Founder, Team or Project Lead, New or Aspiring Manager.
4. **Team size**: No direct reports yet; 1 to 5 people; 6 to 15 people; 16 to 50 people; More than 50.
5. **Focus areas**: pick up to two of the 11 skill areas (tiles with icon, title, tagline).
6. **Reminder**: "When should we nudge you?" Times: 7:30 AM, 8:00 AM, 9:00 AM, 12:00 PM, 5:00 PM, weekdays only. "Remind me at ..." or "Not now".
7. **Account** (optional): email and password to back up progress, or "Continue as guest". Show "By creating an account, you agree to the Terms of use and the Privacy policy" with links.
Progress dots at the top; a back button on every step after the welcome.

## Home (`screens/01-home.png`, `screens/02-home-plan.png`)
* Date eyebrow (for example "THU, DEC 3"), "Good morning / afternoon / evening, {name}".
* "Week N, Day N · {theme}" (taps to the skill area). On weekends: "Weekend · New lessons arrive Monday".
* Status pills: flame with streak days; level pill "Lv N · {level title}" with a thin progress bar.
* **Hero card** (hero gradient): "SCENARIO OF THE DAY · {AREA}", the person's quote in large serif type, their name and role, white "How do you respond?" button. If today's scenario is done it becomes "YOUR NEXT SCENARIO"; if every scenario is done it shows the day's tip. On weekends: "WEEKEND", "Rest up. Great leaders recharge too.", and "Catch up" if any of this week's scenarios are unanswered.
* **This week's micro lesson** card: book icon, "THIS WEEK'S MICRO LESSON · 4 MIN", title, and "Swipe through in a few minutes" / "Pick up where you left off" / "Completed. Nice work."
* **Today's plan** (weekdays only): a vertical timeline of 4 items with XP: Scenario of the Day (+30), Energy Check In (+10), Leader Reflection (+25), Practice Rep (+60). Done items get a green check and strikethrough; the next item has a navy ring. Chip "N of 4 done".
* **Energy check in**: "How is your energy today?" with five emoji buttons: Drained, Stretched, Steady, Energized, Thriving. Private to the user. +10 XP once a day.
* **Ask Coach Ari** card.
* **Leader tip** card (coral tint, dismissible).
* Horizontal tiles: Quizzes, Scenarios, Role Play, Toolkit, Reflect.

## Explore (`screens/03-explore.png`)
Title, search ("Search feedback, conflict, 1:1s..." searches quizzes, scenarios, and role plays), round category shortcuts (Ask Coach, Leader Toolkit, Micro Lessons, Quizzes, Scenarios, Role Play, Change Builder, Reflect), a featured quiz card, a "Leader toolkit" row with See all, "Explore by skill" (all 11 areas with mastery bars; 300 XP = full), and "1:1 conversation starters" cards.

## Practice (`screens/04-practice.png`)
"Practice arena" hero (deep gradient) with role play reps completed; the role play list (avatar initial, title, person and role, difficulty chip Warm up / Moderate / Tough, area chip, best score, +XP); cards for Change Message Builder and Tone Check; "Rehearse your own situation" (opens the coach with a starter line); "This week's scenarios" list.

## Scenario (`screens/05-scenario.png`, `screens/06-scenario-answered.png`)
Area chip, title, setup, the person (initial avatar, name and role) with their quote in a speech bubble, "WHAT DO YOU SAY?" and the choices. After choosing: each choice shows ★★★ style stars and Risky / Solid / Strong; the picked choice and the 3 star choice show feedback; other choices fade. A reward card shows XP and streak ("Great call!" for 3 stars, "Good learning rep" otherwise) and suggests a related role play.

## Micro lesson (`screens/07-lesson-cover.png`, `screens/08-lesson-example.png`, `screens/09-lessons-library.png`)
Segmented progress bar and "n/8" counter, swipeable slides, Back and Next buttons at the bottom (Next is disabled on an unanswered check). Slide designs are described in `../growth-library/README.md`. Completion shows "Lesson complete!" with XP, streak, and any new badges.

## Reflection (`screens/16-reflect.png`)
Area chip, the day's prompt in large serif type, a big text box ("Write freely. This stays private to you."), a word count with "aim for 40+", Save (enabled after 10 characters), and the last three past reflections with dates.

## Quiz
Segmented progress, area chip, question, lettered options (A to D); after picking, the right answer turns green and a wrong pick coral, with "Nice. Here is why it works" or "Not quite. Here is the thinking" and the explanation; results screen with "Perfect score!" or "N of M correct" and XP.

## Coach Ari (`screens/14-coach.png`)
Chat with Ari's avatar "A", a greeting ("Hi, I'm Ari, your leadership coach. I can help you plan a hard conversation, find the right words, or rehearse it with you. What's on your mind?"), suggestion chips (How do I give feedback to a defensive employee?; Two people on my team are in conflict; Help me announce an unpopular change; How do I shift a negative team culture?; My team is tired of constant change; How do I run a better 1:1?; How do I make our meetings shorter and better?; How do I keep my remote team connected?), **bold** support in replies, and the footer note: "Ari coaches the conversation, not the decision. It won't advise on firing, discipline, or legal matters, and follows your company's policies. For safety, harassment, or policy concerns, contact HR. In an emergency, call 911 or 988." First chat of the day earns 15 XP. Server side behavior and guardrails: `../growth-library/reference/coach-edge-function.ts`.

## Role play
Brief card (difficulty, area, person and role, brief), chat where the AI plays the person (starting with their `opener`), a hint "N more replies to unlock your feedback score", then after 3 replies "End and get feedback": score ring (green 80+, amber 65+, coral below) with "Strong and human" / "Good foundation" / "Keep practicing", What worked, Level up, Try this line, and a reward card.

## Change Message Builder
"Announce a change people can get behind." Six questions, each with a hint and a placeholder example, and a 6 segment meter:
1. What is changing? (Plain language, one or two sentences.)
2. Why, and why now? (The problem it solves. Lead with this when you share it.)
3. What stays the same? (Stability anchors people while everything else moves.)
4. What it means for your team (Be concrete about day to day impact.)
5. What we do not know yet (Naming uncertainty builds more trust than guessing.)
6. When they will hear more, and how to give input (A date and a channel turn anxiety into participation.)

Once the first two are answered, a live draft appears, ordered: the why, "Here is what is changing: ...", "What is not changing: ...", "What this means for us: ...", "What we do not know yet: ...", the next step text, and a closing line: "I know change takes energy. My door is open, and I want to hear how this lands for you." Buttons: Polish with Ari (opens the coach with the draft), Share or copy. 35 XP once a day.

## Tone Check (`screens/15-tone-check.png`)
"How will this message land?" Pick a channel (Email, Chat, Text) and audience (Direct report, Whole team, Peer, My boss), paste a message, and see six live checks (pass = green check, fail = amber alert with a tip):
1. **No ALL CAPS**: fails on any word with 4 or more capital letters (short acronyms like CEO or Q3 are fine).
2. **Calm punctuation**: fails on `!!` or `??`.
3. **No pressure words**: fails on asap, immediately, urgent (and Spanish and French equivalents).
4. **No absolutes**: fails on always, never, everyone knows, obviously (and equivalents).
5. **Context included**: fails on a bare "can we talk?" style message of 6 words or fewer.
6. **Readable length** (Email, 250 words max) or **Short enough for chat** (Chat and Text, 80 words max).
"Ask Ari how it will land" sends the message to the coach with the channel and audience (20 XP once a day). "Your message is only sent to Ari when you tap the button."

## Toolkit (`screens/10-toolkit.png`, `screens/11-tool.png`)
Search, category chips, the two interactive builders at the top, then the tools. A tool page has a tinted header (icon, category, minutes, title, summary), sections, templates in a light box with "Share or copy", and "Tailor this with Ari".

## Progress (`screens/12-progress.png`)
Level card (brand gradient): level number badge, title, total XP, bar, "N XP to {next level}". Three stats: Day streak, Best streak, Activities. Weekly goal (5 activities) with Monday to Sunday dots. Skill mastery bars per area. Badges grid (earned in color, locked in gray with a lock). No leaderboard.

## Profile (`screens/13-profile.png`)
Avatar initial, name, role, level, Edit (reopens onboarding questions). Language pills. Preferences: Daily reminder switch, Reminder time, Focus areas and role. Account: backup status, sign in or out. Coach status. Privacy policy, Terms of use. Help and support: Safety & Support Resources (911, 988, HR, and the Employee Assistance Program), Leader Toolkit, Send feedback (when a support email is set). Delete account (or Erase my data for guests) with a confirmation, Reset progress, and the app version.

## Privacy
Reflections and coach conversations are private to the user. Nothing is shared with employers. No ads or third party analytics. Account deletion removes everything. Draft policy and terms: `PRIVACY_POLICY.md`, `TERMS_OF_USE.md` (need legal review and a support email).
