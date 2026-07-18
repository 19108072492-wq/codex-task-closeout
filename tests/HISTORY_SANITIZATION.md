# Public history sanitation note

The public branch intentionally begins at a sanitized test baseline rather than the repository's private development history.

During evaluation, two invalid agents consulted private controller context outside their declared harness. The scored files were rerun under strict isolation, and the invalid runs are represented only by redacted tombstones. Removing the payloads from the working tree was insufficient because a public clone could still recover them from earlier commits, so the release history was re-rooted from clean trees before publication.

Some older raw test files retain pre-sanitation commit hashes as provenance labels. Those objects are intentionally not reachable in the public history. Release claims rely on the current isolated outputs, the two-commit writable-test baseline/result history, controller receipts, and a fresh validation of the current Skill tree.
