# Local Model Translation

> Section group: Film Selection and Translation

## Checklist

- [ ] Use local models for large-volume content such as books, RSS, and scanned documents; do not use them for subtitles—use Claude instead
- [ ] Get the application: open ollama.com/download in your browser, choose macOS / Windows / Linux for your operating system, and download the installer
- [ ] Installation: on Mac, double-click the .dmg and drag it into "Applications"; on Windows, double-click the .exe and click Next through the setup; after installation, allow network access and permissions on first launch
- [ ] Open Terminal: on Mac, press ⌘Space and search for "Terminal"; on Windows, search for PowerShell
- [ ] Verify installation: enter ollama --version in Terminal and press Enter; if you see a version number, it is installed
- [ ] Get a model: open ollama.com/library in your browser and search for the model name; for translation, use maternion/hy-mt2 (Chinese/English/Japanese, about 1.1 GB); for general use, qwen3:4b works
- [ ] Download the model: enter ollama pull maternion/hy-mt2:1.8b in Terminal and press Enter; wait for the progress bar to reach 100% (you can view downloaded models with ollama list)
- [ ] If downloads are slow in China: open hf-mirror.com, search for the GGUF with the same name and download the file, then create a Modelfile with FROM ./file.gguf, and in Terminal run ollama create name -f Modelfile
- [ ] Translate one sentence: enter ollama run maternion/hy-mt2:1.8b in Terminal and press Enter; after >>> appears, paste the original text and press Enter; type /bye to exit
- [ ] Batch translation: save the paragraphs to translate as a txt file with one paragraph per line, split them into chunks (about 20 paragraphs per group), and feed them to it along with a glossary; or run python3 ~/.hermes/bin/tr.py "source text" --to zh
- [ ] Don't want to use the command line: install LM Studio (lmstudio.ai), search for the model in the app, click download, paste the paragraphs into the chat box, and translate directly
- [ ] Setup: models are 1–3 GB and can run with 8 GB of RAM; when translating books/RSS, split by chapter, preserve chapter structure, and spot-check names and numbers when done

## Flower Moon Notes

- Local models: maternion/hy-mt2:1.8b (Chinese/English/Japanese, 1.1 GB), eurollm:1.7b (European languages, 1 GB), gemma3:12b (8.2 GB); local service at 127.0.0.1:11434.
- eurollm repeats Chinese when translating Chinese→English, so use hy-mt2 for Chinese→English; for European languages, use tag-style prompts (fr: … / zh:).

## Practice

You need to translate an EPUB and dozens of RSS items every day, and you have no paid budget. How do you use local models?

- Install Ollama, pull a model, then send the whole book in at once
- Go to ollama.com/download to install Ollama → find a model at ollama.com/library and download it with ollama pull → translate in chunks with a glossary, preserve chapter structure, and spot-check when done
- Send the book to an online translation website

**Answer**: Go to ollama.com/download to install Ollama → find a model at ollama.com/library and download it with ollama pull → translate in chunks with a glossary, preserve chapter structure, and spot-check when done
- Install Ollama, pull a model, then send the whole book in at once — the entire book is too long and will exceed the context window; without chunking or a glossary, it will be inconsistent from beginning to end.
- Go to ollama.com/download to install Ollama → find a model at ollama.com/library and download it with ollama pull → translate in chunks with a glossary, preserve chapter structure, and spot-check when done — Correct. The application is at ollama.com/download, models are at ollama.com/library; pull them with ollama pull in Terminal, then translate with ollama run or tr.py.
- Send the book to an online translation website — there are queues and limits; it is unsuitable for large volumes of content and for privacy.
