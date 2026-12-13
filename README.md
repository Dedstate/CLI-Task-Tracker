# CLI Task Tracker

A small Python command-line task manager with local JSON storage. Built as a solution to the [roadmap.sh task tracker project](https://roadmap.sh/projects/task-tracker).

## Quick start

Run from the repository root with Python 3:

```bash
python3 -m task_tracker.cli_task_tracker --add "Review lecture notes"
python3 -m task_tracker.cli_task_tracker --tasks
python3 -m task_tracker.cli_task_tracker --change-status 0
python3 -m task_tracker.cli_task_tracker --remove 0
```

Tasks are stored in `tasks.json` in the working directory. IDs start at zero and are reassigned after deletion.

## Commands

| Option | Purpose |
| --- | --- |
| `--add TEXT` | Add a task |
| `--tasks` | List tasks |
| `--change-status ID` | Toggle completion |
| `--remove ID` | Remove a task |

The parser also declares `--completed` and `--uncompleted`, but a dispatch bug currently prevents these filters from being reached. The task-management class implements both filters.

## Project layout

- [task.py](task_tracker/task.py): task model and serialization.
- [task_tracker.py](task_tracker/task_tracker.py): storage and task operations.
- [arg_parser.py](task_tracker/arg_parser.py): command-line interface.
- [tests/](tests/): unit tests for the model and tracker.

This is a learning project, not a packaged CLI distribution.

## License

[MIT](LICENSE).
