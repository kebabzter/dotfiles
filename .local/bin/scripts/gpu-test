
#!/usr/bin/env bash

set -u

for cmd in kitty nvidia-smi glmark2 hyprctl; do
    if ! command -v "$cmd" >/dev/null 2>&1; then
        echo "Missing dependency: $cmd"
        exit 1
    fi
done

MONITOR=$(mktemp /tmp/gpu-monitor-XXXXXX.sh)

cat > "$MONITOR" <<'EOF'
#!/usr/bin/env bash

trap 'exit' INT TERM

# Hide cursor and initialize display
printf '\033[?25l'
trap 'printf "\033[?25h"' EXIT

while true; do
    DATA=$(nvidia-smi \
        --query-gpu=name,temperature.gpu,utilization.gpu,power.draw,memory.used,memory.total,clocks.gr \
        --format=csv,noheader)

    IFS=',' read -r NAME TEMP UTIL POWER MEM_USED MEM_TOTAL CLOCK <<< "$DATA"

    # Update existing lines without clearing the screen
    printf '\033[H'
    printf '\033[2K  NVIDIA GPU MONITOR\n'
    printf '\033[2K  ==============================\n'
    printf '\033[2K\n'
    printf '\033[2K  GPU:          %s\n' "$NAME"
    printf '\033[2K  Temperature:  %s\n' "$TEMP"
    printf '\033[2K  Utilization:  %s\n' "$UTIL"
    printf '\033[2K  Power:        %s\n' "$POWER"
    printf '\033[2K  VRAM Used:    %s / %s\n' "$MEM_USED" "$MEM_TOTAL"
    printf '\033[2K  GPU Clock:    %s\n' "$CLOCK"
    printf '\033[2K\n'
    printf '\033[2K  Refresh: 1 second\n'

    sleep 1
done
EOF

chmod +x "$MONITOR"

cleanup() {
    [[ -n "${MONITOR_PID:-}" ]] && kill "$MONITOR_PID" 2>/dev/null || true
    [[ -n "${KITTY_PID:-}" ]] && kill "$KITTY_PID" 2>/dev/null || true
    rm -f "$MONITOR"
}

trap cleanup EXIT INT TERM

# Launch floating monitoring terminal
kitty \
    --title "GPU Monitor" \
    --class "gpu-monitor" \
    --override initial_window_width=55c \
    --override initial_window_height=13c \
    bash "$MONITOR" &

KITTY_PID=$!

# Wait for the monitor window to appear
sleep 1

# Make the monitoring window floating
hyprctl dispatch setfloating title:GPU\ Monitor >/dev/null

# Position and resize the monitor
hyprctl dispatch resizeactive exact 430 230 >/dev/null
hyprctl dispatch centerwindow >/dev/null

# Run benchmark in the original terminal (windowed)
glmark2

