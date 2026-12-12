# hwbot: a Linux hardware Q&A assistant

## Run (GitHub Codespaces, nothing to install on your computer)
    read -rs GROQ_API_KEY && export GROQ_API_KEY   # paste key, press Enter
    python3 hwbot.py            # this machine
    python3 hwbot.py --sample   # RAM answers use labelled sample data

## Design
- **Tool calling:** the LLM picks from five tools. It never writes commands.
- **Safety:** read-only, fixed arguments, no shell, 5 second timeout.
- **Root:** runs as a normal user. `dmidecode` is tried directly, then with `sudo -n` (never prompts).
- **Accuracy:** answers must come from tool results; missing data is reported as unknown.
- **Portability:** missing tools are reported; `/proc` and `/sys` are used where possible.
- **Privacy:** tool results are sent to Groq. For a local model, run Ollama and set
  `LLM_URL=http://localhost:11434/v1/chat/completions` and `LLM_MODEL` to a tool-capable model.

## Limits
- Developed for a cloud Linux environment; not tested on a physical laptop.
- The maximum RAM is what firmware reports and can be wrong. Check the maker's manual.
- Prompt rules reduce but cannot fully prevent wrong answers.
