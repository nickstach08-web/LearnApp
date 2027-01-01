# LernApp

Desktop learning app in Blood (0.0.28). No browser, no server.

## Start (PowerShell, inside this folder)

    blood test
    blood run

Windows needs: Clang 16+ with lld-link (LLVM), and Visual Studio Build Tools with
"Desktop development with C++" and a Windows SDK.

## Add content

    data/subjects/<Subject>/<Theme>/
        content.md        required
        flashcards.json   [{"front": "...", "back": "..."}]
        quiz.json         [{"question": "...", "options": ["..."], "answer": "...", "explanation": "..."}]
        matching.json     {"title": "...", "pairs": [{"term": "...", "definition": "..."}]}

Formulas: write LaTeX as `\\( ... \\)` in a line, or between `\\[` and `\\]` on their own lines.
Lines starting with `> ` are shown as highlighted "remember" boxes.

Restart the app after changing files. Learned flashcards are stored in progress.txt. A quiz round draws 10 random questions.
Maths themes have a Practice tab with generated tasks (practice.blood).

## Not carried over from the Python version

- AI generation with Ollama
