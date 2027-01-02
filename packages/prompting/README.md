# Prompt Master

Source: https://github.com/nidhinjs/prompt-master at commit b9f82f6173b93bc6a2663c131262aa49150ca045. Original MIT license included. Retrieved 2026-12-30.

Adaptation: moved the top-level `version` key into `metadata.version` to satisfy the Codex skill validator. All referenced files are included. Upstream includes model-specific claims; check current provider documentation before relying on them.

Validation: Codex quick_validate.py passed after the metadata adjustment, and unzip -t passed. No behavioral forward test or host integration test has been performed. The standard installer failed with proxy HTTP 403; this package has not been installed. It contains no plugin or service.
