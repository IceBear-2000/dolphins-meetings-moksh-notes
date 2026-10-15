# Dolphins Meetings — Moksh Notes · Spec v0.1 (draft)

Status: draft 2026-10-15, updated 2026-10-15. **Build focus: audio file → director email.**

## 1. Goal

Moksh meets class monitors, students and teachers at the 4 owned Dolphins schools (mostly over Google Meet, almost daily).
The app turns each meeting into:

1. a transcript with **who said what**, in English;
2. a short **report** (summary, key points, problems with solutions) that Moksh reviews and emails to the directors;
3. a growing **memory**: issues tracked over time, and each person's history (later phases).

**Current focus: Phases 1–2, meeting → director email.** Everything else comes later.

## 2. Users

| User | What they do |
|---|---|
| Moksh (admin) | Adds meetings, confirms speakers, edits the report, sends it. |
| Directors: Jagdish Manglani, CA Deepika Manglani | Receive every report. Approve onward recipients with one button. Portal login later. |
| Key team (Iti, Neha Singh, Sageleen, Devander, Nidhi Bhatia, …) | Receive reports once the director approves. Task emails come later. |

## 3. Constraints

- **Budget: NZD 5–10 a month in total** (about USD 3–6).
- **Nothing runs on Moksh's Mac.** Everything runs in the cloud.
- Languages: English, Hindi and Hinglish. Students will be encouraged to speak English.
- Laptop-first UI.
- Only the 4 owned schools: **Dolphins High School (Pratap Nagar), Chaksu, Raja Park, Kanwar Nagar.** Franchises are out of scope.
- AI is used only where it is needed (analysis). Everything else is plain code.
- Delete audio after 3 days unless it is marked "keep".
- Consent is assumed for now. See §10.

## 4. Meeting inputs (3 ways in)

| Input | How | Speaker names | Cost |
|---|---|---|---|
| ~~A. Google Meet transcript~~ | **Dropped: Moksh's Meet has no Transcripts option.** | — | — |
| **B. Audio/video file** (main path) | Upload any file, or use the **in-app recorder** (Chrome records the Meet tab's audio plus Moksh's mic). Sent to AssemblyAI. | Speaker A/B/C labels, which then get named (see §5). | See §8 |
| **C. Text document** | .docx / .pdf / .txt, or pasted text describing a meeting. | From the text. | AI only |

The form for every input asks for: **school** (pick one of the 4), **class/section(s)**, date, meeting type (students / monitors / teachers / other), optional attendees, and notes.

## 5. Speaker naming

1. The transcript arrives with Meet names (input A) or Speaker A/B (input B).
2. The app proposes a name for each speaker using:
   - self-introductions ("I'm Riya, monitor of 9B"), found by the AI in the analysis step;
   - Meet display names;
   - people already known in that school and class.
3. On a **confirm screen**, Moksh sees each speaker with 2–3 sample lines and a dropdown (existing person / new person). He fixes anything wrong.
4. New people are saved with name, school, class and role (student / monitor / teacher / staff).
5. **Shared school device** (one Meet name, several students): the AI splits the speakers using introductions, and Moksh fixes the rest on the same screen.
6. Voice matching across meetings (voiceprints) is **Phase 5**. Speaking style is dropped.

## 6. Analysis (one AI call per meeting, structured JSON output)

The AI gets:
- the transcript;
- the knowledge base;
- that school's profile;
- the school's **open issues**;
- previous notes on the attendees.

It returns:

- **English translation** of every non-English line. The original is kept as well.
- **Quick summary**: 3–5 lines.
- **Important points**.
- **What's working**: teachers and things students like (named).
- **Problems**. Each problem has:
  - a **proposed solution**, tagged `[Said by <name>]` or `[AI suggestion]`;
  - effort and cost: low / medium / high;
  - a **suggested owner** from the key team;
  - **recurring?**: matched against open issues ("raised 3rd time"). Recurring problems go to the top.
- **Suggested recipients** from the key team, for the director to approve.
- **Per-person notes**: what each person raised. These are saved for profiles later.

Writing rules for the AI:
- Very simple, short and easy to read. Only make it longer when that's needed to keep a crucial detail.
- Prefer **quick, cheap, easy** solutions that fit that school (location, students, facilities).

## 7. Review → send

1. The report screen shows every section. Moksh can edit any line, delete items, or reassign owners.
2. **Send** does the following:
   - builds an HTML email and attaches a **PDF report**;
   - sends from **Moksh's Gmail** to Jagdish and Deepika;
   - includes an **"Approve sending to: Neha, Sageleen…"** button. It opens a simple page where the director approves, or changes the list, and the app forwards the report.
3. Every send is logged.

**Issue tracker (minimal, Phase 2).** Each problem becomes or updates an issue with these fields:
- school, title, category;
- status: open / actioned / closed;
- times raised, first seen, last seen;
- linked meetings.

Moksh can change an issue's status. The next report flags recurring issues.

## 8. Stack and costs

| Part | Choice | Why |
|---|---|---|
| App | Next.js (TypeScript) + Tailwind | One codebase for Moksh's admin and the director pages |
| Database / auth / files | Local first: Prisma + SQLite, so there's nothing to sign up for. Move to Supabase (Postgres, Google login, Storage) when the director button needs a public URL | Free tier |
| Hosting | Vercel (free) | Always online for directors |
| Transcription (input B) | **AssemblyAI** (decided) while the free credit lasts. Behind one interface, so Groq can be swapped in | See below |
| Email | Gmail via an App Password (nodemailer). Gmail API OAuth is the fallback | Free, uses Moksh's account |
| AI analysis | **Claude Sonnet 5.5** (decided) | About US$3/month |
| PDF | react-pdf | Runs on Vercel |

**Transcription options (USD per hour of audio):**
- **AssemblyAI** Universal-2: $0.15 + $0.02 for speaker labels = **$0.17/hr**. Hindi supported. **$50 free credit, about 290 hours, roughly 10 months at one hour a day.** Afterwards about $5/month if every meeting is audio.
- **Groq Whisper turbo: $0.04/hr.** No speaker labels, so the AI guesses speakers from introductions and Moksh fixes more on the confirm screen.
- **Meet transcripts (input A): free.** English only, and they need a paid Workspace plan.

**Claude analysis per 1-hour meeting** (about 20k tokens in, 3–6k out):

| Model | Per meeting | Per month (daily) |
|---|---|---|
| Haiku 5.5 | ~$0.005 | ~$0.15 |
| Sonnet 5.5 | ~$0.10 | ~$3 |
| Opus 5.5 | ~$0.20 | ~$6 |

## 9. Data model (rough)

- `School`: id, name, location notes.
- `Person`: name, school, class, role, notes.
- `KeyTeamMember`: name, role, email, schools, responsibilities.
- `Meeting`: date, school, classes, type, source (A/B/C), status, audio path, delete-after date.
- `Segment`: meeting, speaker label, person, start time, original text, English text.
- `Report`: meeting, AI JSON, edited JSON, PDF path, sent at.
- `Issue`: school, title, category, status, times raised, first seen, last seen.
- `IssueMention`: issue, meeting, quote, solution, source tag, suggested owner.
- `EmailLog`: to, subject, report, status, approval token.

## 10. Open questions

- **[LATER] Consent.** Students are minors. Check:
  - recording consent from students, parents and the school;
  - voiceprints, which are biometric data;
  - India's DPDP Act 2023 (needs parental consent for children's data).

  Assume consent until Moksh answers.
- **[OPEN]** Does Meet have a **Recording** option? If not, the in-app recorder is the main way to capture meetings.
- **[LATER]** Key team emails, and which schools Iti, Neha and Sageleen cover. Until then, reports go to the directors only, with no suggested recipients.

## 11. Phases

1. **Pipeline core.** Inputs A/B/C → transcript → speaker confirm screen. Test with a real meeting.
2. **Report.** AI analysis → edit screen → PDF + Gmail send → director approval button → minimal issue tracker.
3. **Memory.** People profiles, pre-meeting brief, search, "Ask your notes" (cheap model, only on matched notes, only when the button is pressed).
4. **Director portal and tasks.** Director login (reports, issues, tasks); 1–2× weekly task-list email (auto-sent); key team updates tasks from a link.
5. **Extras.** Voice matching across meetings, dashboard (top issues by school, trends), other meeting types.
