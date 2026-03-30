# U19972_01
Advanced Operating Systems 

#!/bin/bash
# ============================================================
# U19972 Advanced Operating Systems – Assessment 1
# All Three Tasks in One Script
# ============================================================

# ── Global Files ─────────────────────────────────────────────
SYS_LOG="system_monitor_log.txt"
ARCHIVE_DIR="ArchiveLogs"
JOB_QUEUE="job_queue.txt"
COMPLETED_JOBS="completed_jobs.txt"
SCHED_LOG="scheduler_log.txt"
SUB_DIR="submissions"
SUB_LOG="submission_log.txt"
LOGIN_LOG="login_log.txt"
LOCKED="locked_accounts.txt"
ATTEMPTS="login_attempts.txt"
CRITICAL=("init" "systemd" "kthreadd" "bash" "sshd" "cron" "dbus" "login" "journald")

mkdir -p "$ARCHIVE_DIR" "$SUB_DIR"
touch "$SYS_LOG" "$JOB_QUEUE" "$COMPLETED_JOBS" "$SCHED_LOG" "$SUB_LOG" "$LOGIN_LOG" "$LOCKED" "$ATTEMPTS"

# ── Shared Helpers ────────────────────────────────────────────
log()  { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$SYS_LOG"; }
slog() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >> "$SCHED_LOG"; }
sublog() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "$SUB_LOG"; }
sep()  { echo "------------------------------------------------------------"; }
confirm() { read -rp "Are you sure? (Y/N): " c; [[ "$c" =~ ^[Yy]$ ]]; }

# ============================================================
# TASK 1 – DATA CENTRE PROCESS & RESOURCE MANAGEMENT
# ============================================================
t1_cpu_mem() {
    echo; echo "=== CPU & MEMORY USAGE ==="
    idle=$(top -bn1 | grep -E "Cpu|cpu" | head -1 | awk '{print $8}' | tr -d '%,')
    used=$(echo "100 - ${idle:-0}" | bc 2>/dev/null || echo "N/A")
    mtotal=$(awk '/MemTotal/{print $2}' /proc/meminfo)
    mavail=$(awk '/MemAvailable/{print $2}' /proc/meminfo)
    mused=$(( mtotal - mavail ))
    echo "CPU Used : ${used}%"
    echo "RAM Used : $(( mused/1024 )) MB / $(( mtotal/1024 )) MB ($(awk "BEGIN{printf \"%.1f\", $mused/$mtotal*100}")%)"
    log "Viewed CPU/memory usage."
}

t1_processes() {
    echo; echo "=== TOP 10 MEMORY PROCESSES ==="; sep
    printf "%-8s %-15s %-8s %-8s %s\n" PID USER CPU% MEM% COMMAND; sep
    ps aux --sort=-%mem | awk 'NR>1{printf "%-8s %-15s %-8s %-8s %s\n",$2,$1,$3,$4,$11}' | head -10
    log "Listed top 10 processes."
}

t1_kill() {
    t1_processes
    read -rp "Enter PID to terminate: " pid
    [[ ! "$pid" =~ ^[0-9]+$ ]] && echo "[ERROR] Invalid PID." && return
    ! ps -p "$pid" &>/dev/null && echo "[ERROR] PID $pid not found." && return
    name=$(ps -p "$pid" -o comm= 2>/dev/null)
    for c in "${CRITICAL[@]}"; do
        [[ "$name" == "$c" ]] && echo "[PROTECTED] '$name' is critical." && log "Blocked termination of $name (PID:$pid)." && return
    done
    echo "Terminate: $name (PID: $pid)"
    if confirm; then
        kill "$pid" 2>/dev/null && echo "[SUCCESS] Terminated." && log "Terminated $name (PID:$pid)." \
            || echo "[ERROR] Failed – try sudo." && log "Failed to terminate $name (PID:$pid)."
    else
        echo "[CANCELLED]"; log "Termination of $name cancelled."
    fi
}

t1_disk() {
    read -rp "Directory to inspect: " d
    [[ ! -d "$d" ]] && echo "[ERROR] Not found." && log "Disk inspect failed: $d" && return
    echo; echo "=== DISK USAGE: $d ==="; sep
    du -sh "$d" 2>/dev/null
    du -sh "$d"/* 2>/dev/null | sort -rh | head -15
    log "Disk inspected: $d"
}

t1_archive() {
    read -rp "Directory to scan for logs: " sd
    [[ ! -d "$sd" ]] && echo "[ERROR] Not found." && log "Archive scan failed: $sd" && return
    echo; echo "=== SCANNING FOR LOGS > 50MB ==="; sep
    found=false
    while IFS= read -r -d '' f; do
        sz=$(stat -c%s "$f" 2>/dev/null)
        if (( sz > 50*1024*1024 )); then
            found=true
            ts=$(date '+%Y%m%d_%H%M%S')
            out="$ARCHIVE_DIR/$(basename "$f")_${ts}.gz"
            gzip -c "$f" > "$out" && echo "[ARCHIVED] $f -> $out" && log "Archived $f -> $out" \
                || echo "[ERROR] Could not compress $f"
        fi
    done < <(find "$sd" -type f -name "*.log" -print0 2>/dev/null)
    $found || echo "No log files > 50MB found in $sd."
    asiz=$(du -sb "$ARCHIVE_DIR" 2>/dev/null | awk '{print $1}')
    (( asiz > 1024*1024*1024 )) && echo "WARNING: ArchiveLogs exceeds 1GB!" && log "WARNING: ArchiveLogs > 1GB."
    log "Archive scan complete: $sd"
}

t1_viewlog() { echo; echo "=== SYSTEM LOG ==="; sep; cat "$SYS_LOG"; sep; log "Viewed system log."; }

task1_menu() {
    while true; do
        echo; echo "=== TASK 1: DATA CENTRE MANAGER ==="
        echo "1) CPU & Memory  2) Top Processes  3) Kill Process"
        echo "4) Disk Usage    5) Archive Logs   6) View Log  7) Back"
        read -rp "Select [1-7]: " o
        case "$o" in
            1) t1_cpu_mem ;; 2) t1_processes ;; 3) t1_kill ;;
            4) t1_disk ;; 5) t1_archive ;; 6) t1_viewlog ;;
            7) return ;;
            *) echo "[ERROR] Invalid option." ;;
        esac
    done
}

# ============================================================
# TASK 2 – HPC JOB SCHEDULER
# ============================================================
t2_next_id() {
    local max=0 id
    while IFS='|' read -r id _; do [[ "$id" =~ ^[0-9]+$ ]] && (( id > max )) && max=$id; done < "$JOB_QUEUE"
    while IFS='|' read -r id _; do [[ "$id" =~ ^[0-9]+$ ]] && (( id > max )) && max=$id; done < "$COMPLETED_JOBS"
    echo $(( max + 1 ))
}

t2_view() {
    echo; echo "=== PENDING JOBS ==="; sep
    [[ ! -s "$JOB_QUEUE" ]] && echo "Queue is empty." && return
    printf "%-5s %-12s %-18s %-8s %s\n" ID STUDENT JOB TIME PRIORITY; sep
    while IFS='|' read -r i s j t p; do
        printf "%-5s %-12s %-18s %-8s %s\n" "$i" "$s" "$j" "$t" "$p"
    done < "$JOB_QUEUE"
    slog "Viewed pending jobs."
}

t2_submit() {
    echo; echo "=== SUBMIT JOB ==="
    read -rp "Student ID: " sid; [[ -z "$sid" ]] && echo "[ERROR] Cannot be empty." && return
    read -rp "Job Name: " jname; [[ -z "$jname" ]] && echo "[ERROR] Cannot be empty." && return
    jname="${jname// /_}"
    read -rp "Estimated Time (sec): " etime
    [[ ! "$etime" =~ ^[0-9]+$ || "$etime" -le 0 ]] && echo "[ERROR] Must be positive integer." && return
    read -rp "Priority (1-10): " pri
    [[ ! "$pri" =~ ^[0-9]+$ || "$pri" -lt 1 || "$pri" -gt 10 ]] && echo "[ERROR] Must be 1-10." && return
    id=$(t2_next_id)
    echo "$id|$sid|$jname|$etime|$pri" >> "$JOB_QUEUE"
    echo "[SUCCESS] Job $id submitted: $jname (Student:$sid Time:${etime}s Priority:$pri)"
    slog "Submitted – ID:$id Student:$sid Job:$jname Time:${etime}s Priority:$pri"
}

t2_round_robin() {
    [[ ! -s "$JOB_QUEUE" ]] && echo "Queue empty." && return
    local Q=5
    echo; echo "=== ROUND ROBIN (Quantum=${Q}s) ==="; sep
    declare -a ids stu nam tim pri rem
    while IFS='|' read -r i s j t p; do
        ids+=("$i") stu+=("$s") nam+=("$j") tim+=("$t") pri+=("$p") rem+=("$t")
    done < "$JOB_QUEUE"
    local total=${#ids[@]} round=1
    slog "Round Robin started. Quantum:${Q}s Jobs:$total"
    while true; do
        local done=true
        echo "--- Round $round ---"
        for (( i=0; i<total; i++ )); do
            (( rem[i] <= 0 )) && continue
            done=false
            local run=$(( rem[i] < Q ? rem[i] : Q ))
            rem[$i]=$(( rem[i] - run ))
            printf "  [RUN] %-16s | Student:%-10s | Ran:%ss | Left:%ss\n" "${nam[$i]}" "${stu[$i]}" "$run" "${rem[$i]}"
            slog "RR – ${nam[$i]} Student:${stu[$i]} Ran:${run}s Left:${rem[$i]}s"
            (( rem[i] == 0 )) && echo "  [DONE] ${nam[$i]} complete." && slog "RR DONE – ${nam[$i]}"
        done
        $done && break; (( round++ )); echo
    done
    local ts=$(date '+%Y-%m-%d %H:%M:%S')
    for (( i=0; i<total; i++ )); do
        echo "${ids[$i]}|${stu[$i]}|${nam[$i]}|${tim[$i]}|${pri[$i]}|RoundRobin|$ts" >> "$COMPLETED_JOBS"
    done
    > "$JOB_QUEUE"
    echo; echo "[DONE] $total job(s) processed. Queue cleared."
    slog "Round Robin complete. $total jobs moved to completed."
}

t2_priority() {
    [[ ! -s "$JOB_QUEUE" ]] && echo "Queue empty." && return
    echo; echo "=== PRIORITY SCHEDULING (Highest First) ==="; sep
    local sorted ts
    sorted=$(sort -t'|' -k5 -rn "$JOB_QUEUE")
    ts=$(date '+%Y-%m-%d %H:%M:%S')
    printf "%-5s %-12s %-18s %-8s %s\n" ID STUDENT JOB TIME PRIORITY; sep
    while IFS='|' read -r i s j t p; do
        printf "%-5s %-12s %-18s %-8s %s\n" "$i" "$s" "$j" "$t" "$p"
    done <<< "$sorted"
    echo; echo "--- Executing ---"
    while IFS='|' read -r i s j t p; do
        echo "  [RUN] $j | Student:$s | Priority:$p | Time:${t}s"
        echo "  [DONE] $j complete."; echo
        echo "$i|$s|$j|$t|$p|Priority|$ts" >> "$COMPLETED_JOBS"
        slog "Priority DONE – $j Student:$s Priority:$p"
    done <<< "$sorted"
    > "$JOB_QUEUE"
    echo "[DONE] All jobs processed. Queue cleared."
    slog "Priority scheduling complete."
}

t2_process() {
    [[ ! -s "$JOB_QUEUE" ]] && echo "Queue is empty. Submit jobs first." && return
    echo "1) Round Robin (Quantum=5s)  2) Priority Scheduling"
    read -rp "Select [1-2]: " s
    case "$s" in 1) t2_round_robin ;; 2) t2_priority ;; *) echo "[ERROR] Invalid." ;; esac
}

t2_completed() {
    echo; echo "=== COMPLETED JOBS ==="; sep
    [[ ! -s "$COMPLETED_JOBS" ]] && echo "None yet." && return
    printf "%-5s %-12s %-18s %-8s %-10s %-12s %s\n" ID STUDENT JOB TIME PRI ALGO COMPLETED; sep
    while IFS='|' read -r i s j t p a c; do
        printf "%-5s %-12s %-18s %-8s %-10s %-12s %s\n" "$i" "$s" "$j" "$t" "$p" "$a" "$c"
    done < "$COMPLETED_JOBS"
    slog "Viewed completed jobs."
}

t2_viewlog() { echo; echo "=== SCHEDULER LOG ==="; sep; cat "$SCHED_LOG"; sep; }

task2_menu() {
    while true; do
        echo; echo "=== TASK 2: HPC JOB SCHEDULER ==="
        echo "1) View Queue  2) Submit Job  3) Process Queue"
        echo "4) Completed   5) View Log    6) Back"
        read -rp "Select [1-6]: " o
        case "$o" in
            1) t2_view ;; 2) t2_submit ;; 3) t2_process ;;
            4) t2_completed ;; 5) t2_viewlog ;; 6) return ;;
            *) echo "[ERROR] Invalid option." ;;
        esac
    done
}

# ============================================================
# TASK 3 – SECURE SUBMISSION & ACCESS CONTROL
# ============================================================
t3_validate() {
    local f="$1"
    [[ ! -f "$f" ]] && echo "[ERROR] File not found: $f" && return 1
    local ext="${f##*.}"; ext="${ext,,}"
    [[ "$ext" != "pdf" && "$ext" != "docx" ]] && echo "[REJECTED] Only .pdf and .docx allowed." && return 1
    local sz=$(stat -c%s "$f" 2>/dev/null)
    (( sz > 5*1024*1024 )) && echo "[REJECTED] File exceeds 5MB ($(awk "BEGIN{printf \"%.2f\", $sz/1048576}")MB)." && return 1
    return 0
}

t3_is_dup() {
    local f="$1" fn
    fn=$(basename "$f")
    [[ ! -f "$SUB_DIR/$fn" ]] && return 1
    local h1 h2
    h1=$(md5sum "$f" | awk '{print $1}')
    h2=$(md5sum "$SUB_DIR/$fn" | awk '{print $1}')
    [[ "$h1" == "$h2" ]] && echo "[DUPLICATE] Identical file already submitted." && return 0
    echo "[DUPLICATE] Same filename exists with different content. Rename your file." && return 0
}

t3_submit() {
    echo; echo "=== SUBMIT ASSIGNMENT ==="
    read -rp "Student ID: " sid; [[ -z "$sid" ]] && echo "[ERROR] Cannot be empty." && return
    read -rp "File path: " fp
    t3_validate "$fp" || { sublog "SUBMIT | Student:$sid | File:$(basename "$fp") | REJECTED"; return; }
    t3_is_dup "$fp" && { sublog "SUBMIT | Student:$sid | File:$(basename "$fp") | DUPLICATE"; return; }
    cp "$fp" "$SUB_DIR/$(basename "$fp")" && echo "[SUCCESS] Submitted." \
        && sublog "SUBMIT | Student:$sid | File:$(basename "$fp") | ACCEPTED" \
        || echo "[ERROR] Copy failed."
}

t3_check() {
    read -rp "Filename to check: " fn
    if [[ -f "$SUB_DIR/$fn" ]]; then
        echo "[FOUND] $fn is submitted."
        echo "  MD5: $(md5sum "$SUB_DIR/$fn" | awk '{print $1}')"
    else
        echo "[NOT FOUND] $fn has not been submitted."
    fi
}

t3_list() {
    echo; echo "=== ALL SUBMISSIONS ==="; sep
    local c=0
    for f in "$SUB_DIR"/*; do
        [[ -f "$f" ]] && printf "  %-35s %s KB\n" "$(basename "$f")" "$(( $(stat -c%s "$f")/1024 ))" && (( c++ ))
    done
    (( c == 0 )) && echo "  No submissions." || echo "  Total: $c"
}

t3_is_locked()  { grep -qx "$1" "$LOCKED" 2>/dev/null; }
t3_lock()       { grep -qx "$1" "$LOCKED" 2>/dev/null || echo "$1" >> "$LOCKED"; }

t3_recent_attempts() {
    local sid="$1" now win count=0
    now=$(date +%s); win=$(( now - 60 ))
    while IFS='|' read -r s e; do
        [[ "$s" == "$sid" && "$e" -ge "$win" ]] && (( count++ ))
    done < "$ATTEMPTS"
    echo "$count"
}

t3_failed_count() {
    grep "LOGIN | Student:$1 | Status:FAILED" "$LOGIN_LOG" 2>/dev/null | wc -l
}

t3_login() {
    echo; echo "=== SIMULATE LOGIN ==="
    read -rp "Student ID: " sid; [[ -z "$sid" ]] && echo "[ERROR] Cannot be empty." && return
    if t3_is_locked "$sid"; then
        echo "[LOCKED] Account locked. Contact Examination Board."
        sublog "LOGIN | Student:$sid | Status:DENIED – locked"
        return
    fi
    read -rsp "Password: " pw; echo
    echo "${sid}|$(date +%s)" >> "$ATTEMPTS"
    rc=$(t3_recent_attempts "$sid")
    if (( rc > 3 )); then
        echo "[SUSPICIOUS] Too many attempts within 60s. Account locked."
        t3_lock "$sid"
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] LOGIN | Student:$sid | Status:SUSPICIOUS – locked" | tee -a "$LOGIN_LOG" | tee -a "$SUB_LOG"
        return
    fi
    if [[ "$pw" == "${sid}Pass123" ]]; then
        echo "[SUCCESS] Welcome, $sid!"
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] LOGIN | Student:$sid | Status:SUCCESS" | tee -a "$LOGIN_LOG" | tee -a "$SUB_LOG"
    else
        echo "[FAILED] Incorrect password."
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] LOGIN | Student:$sid | Status:FAILED" | tee -a "$LOGIN_LOG" | tee -a "$SUB_LOG"
        fc=$(t3_failed_count "$sid")
        if (( fc >= 3 )); then
            t3_lock "$sid"
            echo "[LOCKED] Account locked after 3 failed attempts."
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] LOGIN | Student:$sid | Status:ACCOUNT LOCKED" | tee -a "$LOGIN_LOG" | tee -a "$SUB_LOG"
        else
            echo "  Warning: $fc/3 failed attempts. $(( 3 - fc )) remaining."
        fi
    fi
}

t3_viewlog() { echo; echo "=== SUBMISSION LOG ==="; sep; cat "$SUB_LOG"; sep; }

task3_menu() {
    while true; do
        echo; echo "=== TASK 3: SECURE SUBMISSION SYSTEM ==="
        echo "1) Submit File   2) Check Submission  3) List Submissions"
        echo "4) Login         5) View Log           6) Back"
        read -rp "Select [1-6]: " o
        case "$o" in
            1) t3_submit ;; 2) t3_check ;; 3) t3_list ;;
            4) t3_login ;; 5) t3_viewlog ;; 6) return ;;
            *) echo "[ERROR] Invalid option." ;;
        esac
    done
}

# ============================================================
# MAIN MENU
# ============================================================
log "AOS Assessment 1 system started."
slog "Scheduler system started."
sublog "SYSTEM | N/A | Submission system started"

while true; do
    echo
    echo "============================================================"
    echo "   U19972 Advanced Operating Systems – Assessment 1        "
    echo "============================================================"
    echo "  1. Task 1 – Data Centre Process & Resource Manager"
    echo "  2. Task 2 – HPC Job Scheduler"
    echo "  3. Task 3 – Secure Submission & Access Control"
    echo "  4. Bye (Exit)"
    echo "============================================================"
    read -rp "Select [1-4]: " choice
    case "$choice" in
        1) task1_menu ;;
        2) task2_menu ;;
        3) task3_menu ;;
        4)
            echo -n "Are you sure you want to exit? (Y/N): "
            read -r ex
            if [[ "$ex" =~ ^[Yy]$ ]]; then
                log "System exited by user."
                slog "System exited by user."
                sublog "SYSTEM | N/A | System exited"
                echo "Goodbye."
                exit 0
            else
                echo "[CANCELLED] Returning to menu."
            fi
            ;;
        *) echo "[ERROR] Invalid option. Select 1-4." ;;
    esac
done
