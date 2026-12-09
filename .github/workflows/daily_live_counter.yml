import os
import random
import re
import shutil

SRC_DIR = "folder_vids"
DST_DIR = "ordered_vids"

ORDINAL_MAP = {
    "first": 1, "1st": 1, "one": 1,
    "second": 2, "2nd": 2, "two": 2,
    "third": 3, "3rd": 3, "three": 3,
    "fourth": 4, "4th": 4, "four": 4,
    "fifth": 5, "5th": 5, "five": 5,
    "sixth": 6, "6th": 6, "six": 6,
    "seventh": 7, "7th": 7, "seven": 7,
    "eighth": 8, "8th": 8, "eight": 8,
    "ninth": 9, "9th": 9, "nine": 9,
    "tenth": 10, "10th": 10, "ten": 10,
}


def get_mp4_files(directory):
    found = []
    for root, _, filenames in os.walk(directory):
        for name in filenames:
            if name.lower().endswith(".mp4"):
                found.append(os.path.join(root, name))
    return found


def extract_sort_key(path):
    base = os.path.splitext(os.path.basename(path))[0].lower()
    for word, num in ORDINAL_MAP.items():
        pattern = r"(?:^|[^a-z0-9])" + re.escape(word) + r"(?:$|[^a-z0-9])"
        if re.search(pattern, base):
            return (0, num, base)
    match = re.search(r"(\d+)", base)
    if match:
        return (0, int(match.group(1)), base)
    return (1, 0, base)


def main():
    files = get_mp4_files(SRC_DIR)
    if not files:
        raise SystemExit("No .mp4 files found in folder_vids")

    keys = [extract_sort_key(f) for f in files]

    if len(set(keys)) <= 1:
        random.shuffle(files)
        mode = "RANDOM"
    else:
        files.sort(key=extract_sort_key)
        has_numbers = any(k[0] == 0 for k in keys)
        mode = "NUMBER/ORDER" if has_numbers else "ALPHABETICAL"

    print(f"=== Ordering Mode: {mode} ===")
    for idx, src_path in enumerate(files, start=1):
        dest_name = f"src_{idx:03d}_{os.path.basename(src_path)}"
        shutil.copy2(src_path, os.path.join(DST_DIR, dest_name))
        print(f"{idx}. {os.path.basename(src_path)} -> {dest_name}")


if __name__ == "__main__":
    main()
