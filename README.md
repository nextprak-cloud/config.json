# config.json
Python 
import argparse
import json
import os
import shutil
import time
from datetime import datetime

CONFIG_FILE = "config.json"

DEFAULT_CONFIG = {
    "input_dir": "notes_input",
    "priority_dir": "priority_notes",
    "processed_dir": "processed_notes",
    "state_file": "processed_state.json",
    "log_file": "automation.log",
    "interval_seconds": 10,
    "move_processed": False,
    "keywords": ["urgent", "important", "todo", "deadline"],
}


def load_or_create_config():
  if not os.path.exists(CONFIG_FILE):
    with open(CONFIG_FILE, "w", encoding="utf-8") as f:
      json.dump(DEFAULT_CONFIG, f, indent=2)
    return DEFAULT_CONFIG.copy()

  with open(CONFIG_FILE, "r", encoding="utf-8") as f:
    user_cfg = json.load(f)

  # Agar user ne koi naya key nahi likha to default se bhar do
  merged = DEFAULT_CONFIG.copy()
  merged.update(user_cfg)
  return merged


def log_message(log_file, level, msg):
  stamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
  line = f"[{stamp}] [{level}] {msg}"
  print(line)
  try:
    with open(log_file, "a", encoding="utf-8") as f:
      f.write(line + "\n")
  except OSError:
    pass


def load_state(state_file):
  if os.path.exists(state_file):
    try:
      with open(state_file, "r", encoding="utf-8") as f:
        return json.load(f)
    except (json.JSONDecodeError, OSError):
      return {}
  return {}


def save_state(state_file, state):
  with open(state_file, "w", encoding="utf-8") as f:
    json.dump(state, f, indent=2)


def process_single_file(filename, cfg, state):
  input_dir = cfg["input_dir"]
  src_path = os.path.join(input_dir, filename)

  try:
    st = os.stat(src_path)
  except OSError as e:
    log_message(
        cfg["log_file"], "ERROR", f"Stat nahi ho paya '{filename}': {e}"
    )
    return

  signature = f"{st.st_size}_{int(st.st_mtime)}"
  if state.get(filename) == signature:
    return

  try:
    with open(src_path, "r", encoding="utf-8", errors="replace") as f:
      content = f.read()
  except OSError as e:
    log_message(
        cfg["log_file"], "ERROR", f"File padhi nahi ja saki '{filename}': {e}"
    )
    return

  lines = len(content.splitlines())
  words = len(content.split())
  lower_text = content.lower()
  keywords = [k.lower() for k in cfg.get("keywords", [])]
  matched = [k for k in keywords if k in lower_text]

  try:
    if matched:
      os.makedirs(cfg["priority_dir"], exist_ok=True)
      shutil.copy2(src_path, os.path.join(cfg["priority_dir"], filename))
      log_message(
          cfg["log_file"],
          "PRIORITY",
          f"'{filename}' -> match: {', '.join(matched)} (Lines: {lines},"
          f" Words: {words})",
      )
    else:
      log_message(
          cfg["log_file"],
          "INFO",
          f"'{filename}' processed (Lines: {lines}, Words: {words})",
      )

    if cfg.get("move_processed"):
      os.makedirs(cfg["processed_dir"], exist_ok=True)
      shutil.move(src_path, os.path.join(cfg["processed_dir"], filename))

    state[filename] = signature
    save_state(cfg["state_file"], state)

  except OSError as e:
    log_message(
        cfg["log_file"],
        "ERROR",
        f"Action fail hua '{filename}' par: {e}",
    )


def scan_once(cfg, state):
  input_dir = cfg["input_dir"]
  os.makedirs(input_dir, exist_ok=True)

  try:
    entries = sorted(os.listdir(input_dir))
  except OSError as e:
    log_message(
        cfg["log_file"], "ERROR", f"Folder read nahi ho paya '{input_dir}': {e}"
    )
    return

  for name in entries:
    if name.lower().endswith(".txt"):
      full = os.path.join(input_dir, name)
      if os.path.isfile(full):
        process_single_file(name, cfg, state)


def main():
  parser = argparse.ArgumentParser(description="Smart Text File Automator")
  parser.add_argument(
      "--once",
      action="store_true",
      help="Sirf ek baar scan karke band ho jaye",
  )
  parser.add_argument(
      "--interval",
      type=int,
      help="Loop me kitne second baad scan kare (config ko override karega)",
  )
  args = parser.parse_args()

  cfg = load_or_create_config()
  interval = args.interval if args.interval else cfg.get("interval_seconds", 10)
  state = load_state(cfg["state_file"])

  log_message(
      cfg["log_file"],
      "START",
      f"Watching '{cfg['input_dir']}' (interval={interval}s, once={args.once})",
  )

  if args.once:
    scan_once(cfg, state)
    log_message(cfg["log_file"], "DONE", "Ek baar ka scan poora hua.")
    return

  try:
    while True:
      scan_once(cfg, state)
      time.sleep(max(1, interval))
  except KeyboardInterrupt:
    log_message(cfg["log_file"], "STOP", "User dwara tool band kiya gaya.")


if __name__ == "__main__":
  main()
  
