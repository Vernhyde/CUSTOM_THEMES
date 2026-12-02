mkdir -p ~/.config/fish/conf.d && printf '%s\n' \
'# Vernhyde Amber — Dynamic ANSI Fish Theme (follows Ghostty Light/Dark)' \
'set -g fish_color_normal normal' \
'set -g fish_color_param normal' \
'set -g fish_color_command yellow --bold' \
'set -g fish_color_keyword yellow' \
'set -g fish_color_cwd yellow' \
'set -g fish_color_cwd_root red' \
'set -g fish_color_user yellow' \
'set -g fish_color_host yellow' \
'set -g fish_color_host_remote green' \
'set -g fish_color_quote green' \
'set -g fish_color_option cyan' \
'set -g fish_color_redirection cyan' \
'set -g fish_color_escape cyan' \
'set -g fish_color_end blue' \
'set -g fish_color_operator brblue' \
'set -g fish_color_error red' \
'set -g fish_color_status red' \
'set -g fish_color_comment brblack' \
'set -g fish_color_autosuggestion brblack' \
'set -g fish_color_valid_path bryellow --underline' \
'set -g fish_color_cancel -r' \
'set -g fish_color_history_current --bold' \
'set -g fish_color_selection --reverse' \
'set -g fish_color_search_match --reverse --bold' \
'set -g fish_pager_color_progress brblack' \
'set -g fish_pager_color_prefix yellow --bold --underline' \
'set -g fish_pager_color_completion normal' \
'set -g fish_pager_color_description brblack' \
'set -g fish_pager_color_selected_background --reverse' \
'set -g fish_pager_color_selected_prefix --bold --underline' \
'set -g fish_pager_color_selected_completion normal' \
'set -g fish_pager_color_selected_description normal' \
> ~/.config/fish/conf.d/vernhyde_amber.fish \
&& set -eU fish_color_command fish_color_cwd fish_color_host fish_color_operator fish_color_user 2>/dev/null \
; source ~/.config/fish/conf.d/vernhyde_amber.fish
