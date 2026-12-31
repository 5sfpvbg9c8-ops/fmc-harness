# On-site Simultaneous Interpretation

> Section group: Film Selection and Translation

## Checklist

- [ ] One person can do it without relying on an interpreter
- [ ] Before the screening, ask: which languages are present, how many people speak each, and which language each person understands most easily
- [ ] Tools: Doubao mobile App simultaneous interpretation (not the desktop version of Doubao), iFlytek Simultaneous Interpretation
- [ ] Get consent from the actual speaker before starting
- [ ] Do a test run in every language present on site and confirm each one is audible
- [ ] Use a speaker with echo cancellation and a wireless microphone to feed the on-site audio into the phone
- [ ] Mount the phone on a tripod, charge it, and prepare a backup phone
- [ ] Speakers use the language they are most comfortable with; do not ask them to switch to English, and each listener chooses their own channel
- [ ] The host should slow down, say one idea at a time, and leave pauses for translation

### Self-hosted FMC Babel

- [ ] Rehearsal: double-click tools/venue_up.command; the fake engine only outputs test tone and sample subtitles, with no network use and no cost. Before going live, use it to check the QR code, language selection and channels
- [ ] Live translation: ./tools/venue_up.command --real --channels zh,en,… (list the languages present, comma-separated); the key is read from the BABEL_OPENAI_API_KEY environment variable; in mainland China a proxy is needed to reach api.openai.com
- [ ] Target languages: zh, en, ja, ko, fr, de, es, pt, it, ru, hi, id, vi; one session per target language, created only when someone subscribes; listening only is not billed
- [ ] Before a phone can speak: ./tools/venue_up.command --https-mode domain --domain babel.flowermoonclub.com; requires on-site DNS to resolve to this Mac, a valid certificate, and the system proxy not intercepting it

**Flower Moon notes**

- Tested: local rehearsal, HTTPS speaking and listening in desktop Chrome, synthesized Chinese speech → English live translation; physical phones and 50 concurrent listeners have not been verified — do a test run at the venue before a real session.
- Under HTTP, mobile browsers do not send microphone audio and can only listen and read subtitles.

## Practice

During the post-screening discussion, the audience uses different languages, and some are not comfortable with English; you are the only person on site. How should simultaneous interpretation be arranged?

- Ask everyone to speak English and open only an English channel
- Ask each person which language they are most comfortable with, and open one channel per language actually present on site; speakers use their own language, listeners choose their own channel, and each language gets a test run
- Open only Chinese and English channels and ask neighbours to interpret other languages

**Answer**: Ask each person which language they are most comfortable with, and open one channel per language actually present on site; speakers use their own language, listeners choose their own channel, and each language gets a test run
- Ask everyone to speak English and open only an English channel — English is not equally comfortable for everyone; asking people to speak a language they are not fluent in shuts part of the room out of the discussion, and other languages have no channel at all.
- Ask each person which language they are most comfortable with, and open one channel per language actually present on site; speakers use their own language, listeners choose their own channel, and each language gets a test run — Correct. Languages are opened as the room actually needs them, not defaulted to English; each listener picks their own channel, and every language is confirmed by a test run.
- Open only Chinese and English channels and ask neighbours to interpret other languages — That pushes translation onto one listener, who will miss content and cannot take part normally.
