# Config keys (default in parentheses)

`resume` (ask), `reset_5h` (in 5 hours), `weekly_resume` (no), `weekly_reset`; `replies` (short),
`language`, `questions` (auto), `unanswered` (recommended), `preview_link` (yes), `progress` (yes), `result_line` (yes), `batch_choice` (yes); `code`
(full), `large_file` (400), `regression_tests` (yes), `focused_test`, `full_test`, `check_done` (yes);
`visual_preview` (yes), `checked_list` (yes); `supervisor_mode` (yes), `agents_at_once` (3), `min_model`
(haiku), `max_model` (opus), `failures_to_escalate` (2), `calibrate_model` (ask), `refine` (suggest), `team` (propose), `html_report` (yes), `cleanup` (yes), `workspace` (auto), `machine` (yes), `visual_first` (yes), `memory` (auto), `successes_to_lower` (5), `report_max_lines` (30); `map_and_state`
(create), `in_git` (yes), `windows_help` (yes); `commits`, `commit_alone` (no), `never_touch` (folders not
to touch nor read for no reason).

Do not create the config on your own; if the user asks, copy the model (`templates/config.md` in the
Paupertas repository) in their language, translating the comments if needed and keeping the explanation
of each option. If they only say "turn that off", change the key in the config they already use or offer
to create one with it. A user rule in CLAUDE.md wins over the config when both speak about the same thing.
