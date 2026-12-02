# LifeOS

LifeOS is the personal web app I use to run my day: schedule, coursework,
budgets, runs, and lecture notes that line up my handwriting with the recording.
I built it because my deadlines, notes and recordings lived in separate places,
which made it hard to plan a day or find the right moment in a lecture later.

This is the open version. It starts with made-up courses, people and records,
so anyone can try it without an account.

![The Today screen with a fictional schedule, deadlines and reminders](docs/screenshots/today.png)

## Try the demo

Open **[lifeos.jacklai.ca](https://lifeos.jacklai.ca)**. No sign-in is needed.
The demo runs entirely in your browser, and your changes stay in that browser.
Its assistant answers a set of example questions.

https://github.com/user-attachments/assets/5397817a-6c90-41f8-9ad9-6138a0c4023d

## Run it locally

Install Node.js 24 or newer, then:

```sh
git clone https://github.com/jackaI1/lifeos-open.git
cd lifeos-open
npm ci
npm run dev
```

Open <http://127.0.0.1:8787>. The first launch creates a local SQLite database
with the same fictional workspace. Stop the server with Ctrl-C. The
[local guide](docs/local-workspace.md) covers settings, backups and starting
with an empty workspace.

## What it does

- **Today:** the day's schedule, overlapping events, what is due and reminders.
- **School:** courses and tasks ranked by remaining work and days left, plus a
  weekly workload chart that shows when deadlines pile up
  ([details](docs/workload.md)).
- **Lecture notebooks:** write over slides while recording audio, then replay
  the handwriting in step with the recording. Saved recordings can be
  transcribed on your own computer with Whisper, and selecting a sentence jumps
  to that moment and the notes beside it ([setup](docs/whisper.md)).
- **Finances:** transactions, categories and what is left in a weekly, monthly
  or yearly budget.
- **Everyday records:** notes, journal entries, photos, runs, recipes and
  reminders.
- **Assistant:** asks about the saved schedule, coursework and notes. It uses
  example replies by default. It can instead answer from your saved notes on
  your own computer and show the passages it used ([setup](docs/retrieval.md)).
- **Share from a phone:** once installed on a phone, LifeOS appears in the share
  menu, so a link or passage can be saved into a course's study notes.
- **Settings:** themes, 12- or 24-hour time, and verified backups.

The [screen guide](docs/features.md) lists every screen.

## How it's built

The interface is plain JavaScript modules in the browser, with the Finances
screen in React and the workload chart in D3. A small Node.js server stores
records and files in SQLite using Node's built-in driver, and the same routes
check every change for conflicts and keep a history. The public demo bundles
that app with SQLite compiled to WebAssembly, so it needs no server
([how the demo is hosted](HOSTED_DEMO.md)). The optional transcription and
saved-notes answers use models that run on your own computer.

## Tests

```sh
npm test            # unit and API tests, plus the React tests
npm run lint
npm run typecheck
npm run build
npx playwright install chromium
npm run test:smoke  # opens every screen in the built app
npm run test:e2e    # end-to-end browser tests at desktop and phone sizes
```

All tests use fictional data and temporary databases. GitHub Actions runs these
checks on every push (a focused set of the end-to-end tests), along with the
transcription and saved-notes tests. The
[checking guide](docs/verification.md) has more detail.

## License

MIT; see [LICENSE](LICENSE). Bundled libraries and assets keep their own terms,
listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), with demo media
sources in [ASSET_PROVENANCE.md](ASSET_PROVENANCE.md).
