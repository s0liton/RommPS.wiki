Thanks for wanting to help. A lot of RommPS's emulator support exists because people sent in folder layouts, saves and bug reports.

## Request an emulator profile

The quickest way to get a new emulator supported is an [Emulator/App Submission](https://github.com/s0liton/RommPS/issues/new?template=emulator-app-submission.md) issue. It asks for:

- The app's name, title ID and GitHub (or wherever it's hosted)
- What it does
- Where it keeps **games**, **saves**, **save states** and **BIOS/system files**

The more detail you give on the save files (names, extensions, one file per game or one shared file, a sample save if you can), the faster it goes. If you already wrote a [custom profile](Custom-Emulator-Profiles) that works, paste it in.

Most new emulators only need a preset change, which reaches everyone through a [preset update](Updates#emulator-profiles-update-separately) without a new app version. Some need a code change (new save formats, odd folder layouts) and ship with the next release.

## Report a bug

See [Reporting a Bug](Reporting-a-Bug). A diagnostic bundle makes a huge difference.

## Pull requests

- Send them to [RommPS](https://github.com/s0liton/RommPS), including RommDeck changes. The RommDeck repo is a copy that gets replaced on every push.
- Branch from `main`.
- Run `make unit` and `tests/e2e.sh` before opening it. CI runs those and more.
- Keep the style: `make format` uses the repo's `.clang-format`, and `make lint` should stay quiet.
- If you touch an `emulators.json`, bump its `version` and rerun `tools/emulators-doc.py`.
- RommPS sticks strictly to RomM's API. Anything that needs a server-side change belongs in [RomM](https://github.com/rommapp/romm) first.

See [Architecture](Architecture) and [Building from Source](Building-from-Source) to get going.

## AI assistance and code

It is my opinion that AI should augment but not replace your human abilities when building your applications. AI is remarkable stuff that can truly help development move along or take care of tedious tasks for you, but it must be used methodically and carefully to not introduce vulnerabilities or bugs. With that said, I generally tend NOT to accept PRs containing AI generated code if I do not have the time to vet it out line by line. If you wish to contribute and use AI to generate more than 25% of your code, ensure you stick to the following guidelines:

- No AI attribution, credit, or claims are ever allowed in the codebase or comments due to legal and ethical concerns.
- All features, bug fixes, or changes produced must be HUMAN tested, that means good ol' QA, put your hands on the controller and try everything testing.
- Have your agents work on one feature, bug fix, or unit of work at a time.
- Have your agents keep security and vulnerability prevention as a priority while they work.
- Have your agents build appropriate automated end to end testing like what exists in the repo today.
- Take time to familiarize yourself with the codebase, even if you ask an agent to ELI5 for you. I want you to understand how what you're working on actually works.

## Support the project

If RommPS saves your saves, you can [buy me a coffee](https://ko-fi.com/M7G128GENT). I also stream development on [YouTube](https://www.youtube.com/@soliton_radar) sometimes.
