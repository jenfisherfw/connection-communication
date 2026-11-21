# Bring the Rapport content into your Lovable learning platform

This guide moves everything built in Rapport (the 52 week curriculum, 260 scenarios, 52 micro lessons, the Leader Toolkit, quizzes, badges, and Coach Ari) into your Lovable app as a **Growth Library**. Work through it one prompt at a time. Lovable does its best work in focused steps, and it is easier to catch problems early.

## Step 0: Put the content files in your Lovable project (one time, about 10 minutes)

Lovable can only use files that are inside its own project. The content lives in this repository in the folder `export/growth-library`.

1. In Lovable, open your project and connect it to GitHub if you have not already (the GitHub button at the top right, then **Connect**). Lovable creates a repository for your project.
2. On your computer, download the content: on github.com, open the **connection-communication** repository, click the green **Code** button, then **Download ZIP**, and unzip it.
3. On github.com, open your **Lovable project's** repository and click into the **public** folder.
4. Inside `public`, click **Add file**, then **Upload files**, and drag the whole `growth-library` folder (it is inside the `export` folder of the unzipped download) onto the page. GitHub keeps the folder structure, so the files land in `public/growth-library`. If they end up somewhere else, that's fine: Prompt 1 asks Lovable to move them.
5. Click **Commit changes**. Within a minute Lovable sees the new files.

Keep the folder's `README.md`: it explains every file and rule, and the prompts tell Lovable to read it.

---

## Prompt 1: Plan and foundation

Paste this into Lovable first.

```
I'm adding a "Growth Library" section to my existing learning platform. It's a leadership communication program for people leaders and HR professionals: a 52 week weekday curriculum of practice scenarios, weekly micro lessons, a Leader Toolkit of templates, quizzes, reflections, XP, streaks, and badges, in English, Spanish, and French.

All the content already exists as JSON in public/growth-library (one folder per language: en, es, fr). Read public/growth-library/README.md first. It describes every file, the curriculum rules, the scoring, XP, streak and badge rules, and the safety guardrails. Treat the README as the source of truth for behavior. (If the folder was uploaded somewhere else in the repo, move it to public/growth-library first.)

Ground rules for this whole project:
1. Do not rewrite, shorten, or "improve" any content text. Display it exactly as it is in the JSON.
2. Fit into my existing app: use my current authentication, navigation, layout, fonts, colors, and components. Add Growth Library as a new section in my main navigation.
3. Do not change or remove any of my existing pages, tables, or features without asking me first.
4. Mobile first and accessible: large tap targets, readable text, good contrast, keyboard friendly.
5. Load content from the JSON files at runtime for the user's language, falling back to English. Do not copy the content into the database.

For this first step only:
A. Read the README and the JSON structure, then give me a short plan for the full Growth Library (pages, components, and the database tables you'll need for progress), and tell me anything in my current app that affects it.
B. Build the foundation: a typed content loader for the JSON files (by language), and a Growth Library home page with sections for Today, Micro Lessons, Toolkit, Quizzes, and Skill Areas, using placeholder cards where later steps will add the features.
C. Create database tables for progress with row level security so each user can only read and write their own rows: a growth profile (user id, start date, language, total XP, current streak, best streak, last active date, micro lesson slide positions), completed activities (user id, activity type, item id, score, XP earned, completed at), reflections (user id, prompt id, prompt text, body, created at), and earned badges (user id, badge id, earned at). When a signed in user first opens Growth Library, create their growth profile with today as the start date.

Stop after this step and show me what you built.
```

## Prompt 2: Daily curriculum and scenarios

```
Next, build the daily curriculum and scenario player, following the rules in public/growth-library/README.md exactly.

1. "Today" card on the Growth Library home: work out the user's curriculum day from their start date, counting only Monday to Friday, and show "Week N, Day N" with the week's theme. On Saturday and Sunday show a rest message and offer any scenarios from this week they haven't answered yet as optional catch up.
2. Today's scenario comes from curriculum_days.json. If it's already answered, offer the next unanswered scenario in curriculum order. If all are answered, show today's tip.
3. Scenario player page: area label, title, setup, the person's name and role, their quote in a speech bubble, then the choices in the given order. Never show scores before the user picks. After they pick: show stars and label (1 Risky, 2 Solid, 3 Strong) and the feedback for their choice, and also show the 3 star choice with its feedback. Award XP with the README formula and save the completed activity.
4. Show today's reflection prompt with a text box; saving it stores the reflection (private to the user) and awards 25 XP. Show today's tip on the Today card.
5. A "This week's scenarios" list showing the 5 scenarios of the current week with completed checkmarks.
6. A Skill Areas page listing the 11 areas from skill_areas.json, each opening a page with that area's scenarios and quizzes.
```

## Prompt 3: Weekly micro lessons

```
Now build the weekly micro lessons from micro_lessons.json, following the README.

1. A swipeable slide deck page for one lesson (swipe or Next and Back buttons, with a progress bar of segments at the top and "3/8" style counter). Design each slide kind distinctly:
   cover: a bold gradient card with the focus (Communication or Leading change), minutes, title, and body.
   idea: "Key idea" label, title, body, optional bullets.
   example: "Say it better" label, a red tinted "Instead of" box and a green tinted "Try" box, then the why text.
   check: "Quick check" question with tappable options; after picking, highlight right and wrong and show the explanation. The user must answer before moving on.
   action: a warm tinted "Try it this week" card.
   takeaway: "Remember" with 3 check marked bullets.
2. Save the slide position as the user moves so they can resume. On the last slide, "Complete lesson" awards 40 XP, records completion, and shows a celebration with any new badges.
3. Lesson N unlocks in curriculum week N. A Micro Lessons library page lists all 52 with status (Done, Continue, This week, Start, or locked with "Week N"), a progress bar "X of 52 complete", and the six lesson badges as locked or earned icons.
4. Add a "This week's micro lesson" card to the Growth Library home that opens the current week's lesson.
```

## Prompt 4: Leader Toolkit

```
Now build the Leader Toolkit from toolkit.json.

1. A Toolkit page with a search box and category filter chips (All, Time & priorities, Meetings, Conversations, Leading change, Team) and a card for each tool with its icon, title, summary, category, and minutes.
2. A tool page that renders each section: heading, body text, bullets, and templates. Show each template in a monospaced, lightly tinted box that keeps line breaks, with a "Copy" button that copies the text to the clipboard and briefly shows "Copied". On phones also offer the native share sheet if available.
3. Make it easy for me to add my own tools later: a clear, commented place (a JSON file in public/growth-library/custom/toolkit.json, merged into the list) with one example, and a short note in the README explaining how.
```

## Prompt 5: Progress, streaks, levels, and badges

```
Now add the progress and rewards system, following the README rules exactly.

1. XP total and level (from levels.json) with a progress bar to the next level, current streak and best streak (weekends never break a streak), and a weekly goal of 5 activities.
2. Badges from badges.json with the criteria table in the README. Check for new badges after every completed activity, save them, and show a celebration when one is earned. A badges grid shows earned badges in color and locked ones in gray.
3. A Growth Library progress page with: level card, streaks, weekly goal, XP by skill area as bars, and the badges grid.
4. If my platform already has its own points, levels, or badges, tell me before building this, and suggest how to connect them instead of duplicating.
```

## Prompt 6: Quizzes

```
Add the quizzes from quizzes.json: a quiz page that shows one question at a time with lettered options, reveals right and wrong after each pick with the "why" explanation, then a results screen with the score and XP (README formula). A perfect score unlocks the quiz-ace badge. Link quizzes from the Growth Library home and from each skill area page.
```

## Prompt 7: Languages

```
Make the whole Growth Library work in English, Spanish, and French.

1. Load content from public/growth-library/{en|es|fr} based on the user's language, falling back to English for anything missing. Ids are the same in every language, so progress carries over when someone switches language.
2. Translate every interface label I've added in the Growth Library (buttons, headings, empty states, celebrations) into Spanish (use "tú") and French (use "vous").
3. If my platform already has a language setting, use it. If not, add a language picker to the Growth Library settings.
4. Dates and weekday names should follow the selected language.
```

## Prompt 8 (optional): Coach Ari, the AI coach

You need your Anthropic API key for this one. Lovable will ask you to add it as a secret; never paste it into the chat.

```
Add an AI coach called Ari to the Growth Library, ported from the working Supabase edge function in public/growth-library/reference/coach-edge-function.ts.

1. Create an edge function with the same modes: "coach" (open coaching chat), "roleplay" (the AI plays the person from roleplays.json using its persona and brief), and "feedback" (scores a finished role play 0 to 100 with strengths, improvements, and one better line, as structured JSON). Use the Anthropic API with the ANTHROPIC_API_KEY secret, the same model, and require a signed in user.
2. Keep the safety design exactly as in the reference file: the GUARDRAILS text appended last to every system prompt, the danger and misconduct detection in English, Spanish, and French, the translated safety notes (emergency numbers, routing to HR) added to replies, and stepping out of a role play when someone may be in danger. Ari must never recommend firing, discipline, or anything that breaks the law or company policy.
3. Reply in the user's language, and include their name, role, team size, and focus areas as context when known.
4. Enforce a daily limit of 40 AI requests per user, tracked in a table that only the edge function can write to.
5. Build a chat page for Ari with suggested starter questions and the note: "Ari coaches the conversation, not the decision. It won't advise on firing, discipline, or legal matters, and follows your company's policies. For safety, harassment, or policy concerns, contact HR. In an emergency, call 911 or 988."
6. Build the role play page: brief card, chat with the AI playing the person, and after at least 3 replies an "End and get feedback" button that shows the score, what worked, what to improve, the better line, and awards XP.
7. On each tool page, add a "Tailor this with Ari" button that opens the chat with a starter message about that tool.
Do not put the API key in client code.
```

## Prompt 9: Final check

```
Review the whole Growth Library against public/growth-library/README.md and fix anything that doesn't match: the weekday curriculum and weekend behavior, scoring and XP formulas, streaks, lesson unlocking, every badge rule, language fallback, row level security on every new table, and that no content text was changed. Then test on a phone sized screen and list anything you couldn't verify.
```

---

## Tips for working in Lovable
* Send one prompt at a time and check the result before moving on. If something looks off, describe what you see ("the check slide lets me skip ahead without answering") rather than starting over.
* If Lovable suggests a big rewrite of something that already works, ask it to make the smallest change instead.
* Your existing platform comes first: if a step would change existing features, ask Lovable to explain the change before approving it.
* The privacy policy and terms in Rapport (`src/data/legal.ts`) describe Rapport's data handling. Your platform needs its own policy covering the Growth Library data and Coach Ari, so share these with your lawyer when you update yours.
