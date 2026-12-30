# Subtitle Translation and Production

> Section group: Film Selection and Subtitling

## Checklist

- [ ] Mainly English-language films: first transcribe the audio track to get a first-pass dialogue script; if original subtitles are available, compare against them as well
- [ ] Multimodal proofreading: check sound, visuals, context, and background together; log lip movement, shot changes, on-screen slogans, manuscripts, newspaper clippings, lyrics, and screen flashes in an issue list
- [ ] Use Claude for subtitle translation (best quality); after translating, review the visuals and context for proofreading
- [ ] Two rounds of human review: the text round checks missing lines, typos, terminology, numbers, and proper nouns; the audiovisual round plays from the start, focusing on flagged issues, shot changes, overlays, and end credits
- [ ] Create a glossary first: automatically extract candidate proper nouns, organizations, and terms from the source text and first draft, then decide the translated name for each entry; look up personal names in a name-translation dictionary, look up subject terms on TermOnline, write new terms back to the reference table, and resolve conflicts according to the reference table
- [ ] Keep proper nouns, terms, numbers, and repeated lines consistent throughout; use only one form for the same film and the same person across the entire film
- [ ] Before finalizing, run a terminology check: block prohibited forms immediately, and mark undecided items as pending review
- [ ] Align the timeline to speech and visual events, rather than forcing it to source subtitle line numbers; different languages may use different line breaks
- [ ] Create separate events for on-screen text: slogans / signs, manuscript poetry lines, newspaper clippings, lyrics, flashes, and overlays, handled according to appearance time and line breaks
- [ ] First watch once with external subtitles, then decide whether to burn them into the picture or make a separate subtitle track; embed fonts in ASS
- [ ] Check all four columns—text, timing, on-screen readability, and style—before moving to MKV / DCP

## Flower Moon Notes

- La Bola Negra subtitles: cross-check English dialogue + Spanish transcription candidates + script + visuals against one another; need to handle on-screen slogans, manuscript fragments, poetry lines, overlays, and flashes.
- Subtitle standards references: [Montage Subtitle Encyclopedia](https://github.com/MontageSubs/wiki), [Translation experience shared by a subtitle group member](https://www.sohu.com/a/237571727_664564), [Introduction to the production workflow for Chinese-localized subtitles](https://www.batcavecn.com/?p=18227), [MetricSubs Beginner's Guide](https://docs.metricsubs.org/zh-cn/latest/newbieguide/translate.html).
- Papers: [A Comparative Study of Subtitle Translation in Modern Family](https://pdf.hanspub.org/ml_2916321.pdf), [A Study of Subtitle Translation in Criminal Minds](https://pdf.hanspub.org/ml_2915836.pdf), [A Study of Subtitle Translation in The Croods](https://cohd.cau.edu.cn/module/download/downfile.jsp?classid=0&filename=aa17f4d9519d4d34957bed98a51ee2ac.pdf).
- Terminology and name translations: [TermOnline](https://www.termonline.cn/) (subject terminology), [Dictionary of Foreign Names in Chinese](https://nametochinese.com/) (comprehensive Chinese translations of personal and place names), [Xinhua News Agency Names Translation Office](https://zh.wikipedia.org/wiki/%E6%96%B0%E5%8D%8E%E7%A4%BE%E8%AF%91%E5%90%8D%E5%AE%A4) A Comprehensive Dictionary of World Personal Names.
- La Bola Negra subtitles were produced in 13 languages; The Color of Pomegranates will not have Armenian added.

## Practice

A batch of translations comes back, and the validation script reports that a month number in one item does not match. What should you do?

- Discard the entire batch and run it again
- Retry only that item (up to three rounds); if it still fails, skip only that item and save the rest as usual
- Change the number manually and deliver it directly after the change

**Answer**: Retry only that item (up to three rounds); if it still fails, skip only that item and save the rest as usual
- Discard the entire batch and run it again — invalidating the whole batch because one item is wrong is not worth the time or cost.
- Retry only that item (up to three rounds); if it still fails, skip only that item and save the rest as usual — Correct. Validation is done item by item: retry a single item, and if it repeatedly fails, skip that item without holding up the whole batch.
- Change the number manually and deliver it directly after the change — Changing a number requires going back to the context to verify it; you cannot just guess, and you also need to log this item.
