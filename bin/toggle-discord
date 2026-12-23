#!/usr/bin/env bash
# =============================================================================
#  toggle-discord — focus Discord, or close it back to the tray
#
#  Behaviour:
#    · Discord is focused          → close its window (keeps the app in tray)
#    · Discord is open/unfocused   → raise and focus its window
#    · Discord is tray-only/closed → launch (or reveal) it
#
#  Uses kdotool so this works on KDE Plasma 6 Wayland, not just X11.
# =============================================================================

set -Eeuo pipefail

# Prefer kdotool from PATH, but fall back to the user-local binary that
# `restore` installs — some desktop sessions do not put ~/.local/bin on PATH.
KDOtool="${KDOtool:-$(command -v kdotool 2>/dev/null || printf '%s' "$HOME/.local/bin/kdotool")}"
DISCORD_CMD="${DISCORD_CMD:-discord}"

active="$("$KDOtool" getactivewindow 2>/dev/null || true)"
if [ -n "$active" ]; then
    class="$("$KDOtool" getwindowclassname "$active" 2>/dev/null || true)"
    if [[ "${class,,}" == discord* ]]; then
        "$KDOtool" windowclose "$active"
        exit 0
    fi
fi

# Match the Discord app class, but ignore unrelated titles containing "discord".
windows="$("$KDOtool" search --class '^discord$' 2>/dev/null || true)"
if [ -n "$windows" ]; then
    first="$(printf '%s\n' "$windows" | head -n 1)"
    "$KDOtool" windowactivate "$first"
else
    nohup "$DISCORD_CMD" >/dev/null 2>&1 &
fi
