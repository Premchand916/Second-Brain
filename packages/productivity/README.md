# I Have ADHD: Codex adaptation

Source: https://github.com/ayghri/i-have-adhd at commit 658a9d0ff51e087300d864d8fa3569426337f997. MIT license included. Retrieved 2027-01-02.

Adaptation: removed the unsupported `disable-model-invocation` frontmatter field. The bundled Codex `agents/openai.yaml` preserves `allow_implicit_invocation: false`. This adaptation is for Codex and does not guarantee explicit-only behavior in other hosts. The Gemini command is retained as upstream reference and was not installed or tested.

Validation: Codex quick_validate.py and unzip -t passed. No behavioral or host integration test was performed. Not installed. No hooks or plugin code included. Broad statements in the skill about ADHD are upstream wording and should not be interpreted as medical facts applicable to all readers.
