# Cloud Sync

The owner uses this repository to collect finished work from Codex Cloud and retrieve it with GitHub Desktop on Windows.

- Use the existing checkout for work assigned to this repository.
- Store each project in `projects/<project-name>/`. Keep its source, assets, and any instructions needed to run it together.
- Store standalone deliverables in `files/<task-name>/`. Group related files and use descriptive filenames. Reuse an existing project or task folder when continuing the same work.
- Commit only the files for the current task. Keep credentials, private data, temporary files, dependency directories, and build caches out of this public repository.
- When the deliverable is ready and the task allows publication, push the commit to `origin/main` so the owner can pull it in GitHub Desktop. Use a normal push and preserve concurrent changes. If publication fails, report the local paths and the specific blocker.
