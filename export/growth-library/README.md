# Growth Library content export

Everything from the Rapport app, ready to drop into another app (for example a Lovable project). One folder per language: `en`, `es`, `fr`. Every language folder has the same files, the same ids, and the same order, so English, Spanish, and French versions of an item always share an id. Scores and correct answers are identical across languages.

## Files (in each language folder)

| File | What it is | Key fields |
| --- | --- | --- |
| `skill_areas.json` | 11 skill areas (Feedback, Listening, Trust, Meetings, Change, Culture, ...) | `id`, `title`, `tagline`, `icon` (Feather icon name), `color` (hex) |
| `curriculum_days.json` | The 52 week weekday curriculum: 260 days in order | `day_number` (1 to 260), `week` (1 to 52), `day_of_week` (1 to 5, Monday to Friday), `theme`, `area`, `level_up_week` (true for mixed practice weeks), `scenario_id`, `reflection_id`, `tip_id` |
| `scenarios.json` | 260 scenarios | `id`, `area`, `title`, `setup`, `person`, `quote`, `xp`, `choices[]` with `text`, `score` (1, 2 or 3; exactly one choice scores 3), `feedback` |
| `reflection_prompts.json` | 260 reflection prompts | `id`, `area`, `prompt` |
| `tips.json` | Leader tips | `id`, `text` |
| `micro_lessons.json` | 52 weekly micro lessons (3 to 5 minutes each) | `id`, `week` (unlocks in that week), `focus` (`communication` or `change`), `minutes`, `title`, `subtitle`, `slides[]` |
| `toolkit.json` | 15 Leader Toolkit tools | `id`, `category` (`time`, `meetings`, `conversations`, `change`, `team`), `icon`, `minutes`, `title`, `summary`, `sections[]` with `heading` and optional `body`, `bullets`, `template` |
| `quizzes.json` | 10 quizzes | `id`, `area`, `title`, `subtitle`, `minutes`, `xp`, `questions[]` with `q`, `options[]`, `answer` (index), `why` |
| `roleplays.json` | 11 AI role play setups | `id`, `area`, `title`, `person`, `role`, `difficulty`, `brief`, `opener`, `persona` (instructions for the AI), `xp` |
| `badges.json` | 18 badges | `id`, `title`, `description`, `icon`, `color` |
| `levels.json` | 7 levels | `level`, `title`, `xp` (XP needed) |
| `conversation_starters.json` | 1:1 conversation starters | `tag`, `text` |

### Micro lesson slide kinds
Every lesson runs: `cover`, two or three `idea`, one `example`, one `check`, one `action`, `takeaway`.
* `cover`: `title`, `body`
* `idea`: `title`, `body`, optional `bullets`
* `example`: `title`, `instead` (what leaders usually say), `tryThis` (a better line), `why`
* `check`: `question`, `options[]`, `answer` (index of the right option), `explain`
* `action`: `title`, `body` (something to try this week)
* `takeaway`: `title`, `bullets` (exactly 3)

## The rules the app uses

**Weekday curriculum.** Each person starts at day 1 on the date they join. Only Monday to Friday count. Today's day number = the number of weekdays from their start date up to today, plus 1. On Saturday and Sunday there is no new lesson: show Friday's content as a catch up option and a rest message. Week number = `floor((day_number - 1) / 5) + 1`. After day 260 the schedule starts again at day 1. Weeks with `level_up_week: true` mix the toughest scenarios from earlier themes.

**Scenario scoring.** Show the choices in the order given and never reveal scores before the person chooses. After choosing, show stars (1 Risky, 2 Solid, 3 Strong) and the feedback for their choice and for the 3 star choice. XP earned = `round(xp × (0.4 + 0.6 × score / 3))`. Repeating an activity already completed earns one quarter of the XP.

**Other XP.** Quiz: `round(xp × (0.5 + share_correct / 2))`. Role play: `round(xp × (0.5 + feedback_score / 200))` where the AI feedback score is 0 to 100. Reflection: 25. Energy check in: 10. First coach chat of the day: 15. Micro lesson: 40.

**If today's scenario is already answered,** offer the next unanswered scenario in curriculum order. If every scenario is answered, show the day's tip instead.

**Micro lessons.** Lesson N unlocks in curriculum week N (completed and earlier lessons stay open). The check slide must be answered before moving on. Save the slide position so people can resume. Completing a lesson earns 40 XP. Lessons with `focus: change` count toward the Change Ready badge.

**Streaks.** A streak continues if the person was active on the most recent weekday (or over the weekend since). Weekends never break a streak.

**Levels.** A person's level is the highest level in `levels.json` whose `xp` they have reached.

**Badges.**

| Badge id | Earned when |
| --- | --- |
| `first-step` | First completed activity |
| `streak-3`, `streak-7` | Best streak reaches 3 or 7 days |
| `quiz-ace` | A perfect score on any quiz |
| `roleplay-1` | First finished AI role play |
| `reflector` | 3 reflections written |
| `change-champion`, `culture-builder`, `meeting-master`, `connector` | 100 XP earned in the change, culture, meetings, or oneonones skill area |
| `well-rounded` | Some XP in every skill area |
| `level-5` | Reaching level 5 |
| `lesson-1`, `lessons-4`, `lessons-13`, `lessons-26`, `lessons-52` | That many micro lessons completed |
| `change-ready` | Every micro lesson with `focus: change` completed |

## Safety guardrails to keep
The content teaches communication, never HR decisions. Anything involving harassment, discrimination, threats, safety, layoffs, or legal matters routes to HR and company policy. If an AI coach is added, reuse the guardrails, the danger and misconduct detection, and the safety notes in `reference/coach-edge-function.ts` (the Rapport Supabase edge function). It needs an `ANTHROPIC_API_KEY` secret.
