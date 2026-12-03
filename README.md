# spotters-log
aviation logger made from python
code:
import tkinter as tk 
from tkinter import filedialog, messagebox, ttk 
from PIL import Image, ImageTk 
import json 
import os 
import shutil 
import zipfile 
import webbrowser 
import urllib.parse 
from collections import Counter

 
# ------------------ PORTABLE PATH SETUP ------------------ 

BASE_DIR = os.path.dirname(os.path.abspath(__file__)) 
DATA_FILE = os.path.join(BASE_DIR, "spotting_data.json") 
PHOTO_DIR = os.path.join(BASE_DIR, "photos") 
LOGO_DIR = os.path.join(BASE_DIR, "airline_logos") 
MAP_FILE = os.path.join(BASE_DIR, "spotting_map.html") 

os.makedirs(PHOTO_DIR, exist_ok=True) 
os.makedirs(LOGO_DIR, exist_ok=True) 

 
# ------------------ DATA & RARITY COLORS ------------------ 

log_data = {} 
search_var = None 
is_dark_mode = False 

RARITY_COLORS = { 
    "Common": "#d3d3d3",    # Grey 
    "Uncommon": "#90ee90",  # Green 
    "Rare": "#add8e6",      # Blue 
    "Legendary": "#ffd700", # Gold 
    "Mythical": "#dda0dd",  # Purple 
    "Unreal": "#333333",    # Black 
    "How": "#ff4d4d"        # Red 
} 

 
# ------------------ FUNCTIONS ------------------ 

def save_data(): 
    with open(DATA_FILE, "w") as f: 
        json.dump(log_data, f, indent=2) 
    status_var.set("Data saved ✔") 

def load_data(): 
    global log_data 
    if os.path.exists(DATA_FILE): 
        with open(DATA_FILE, "r") as f: 
            log_data = json.load(f) 
        normalize_and_merge_data() 
        update_display() 
        status_var.set("Data loaded ✔") 
    else: 
        status_var.set("No save file found") 

def normalize_and_merge_data():
    global log_data
    new_log_data = {}
    for airline, types in log_data.items():
        new_log_data[airline] = {}
        for aircraft_type, regs in types.items():
            merged_regs = {}
            for e in regs:
                if isinstance(e, str):
                    regi = e
                    e_dict = {"registration": regi, "note": "", "photos": [], "airport": "", "date": "", "rarity": "Common"}
                else:
                    regi = e.get("registration", "Unknown")
                    if "photos" not in e:
                        old_photo = e.get("photo")
                        e["photos"] = [old_photo] if old_photo else []
                        if "photo" in e:
                            del e["photo"]
                    if "airport" not in e: e["airport"] = ""
                    if "date" not in e: e["date"] = ""
                    if "rarity" not in e: e["rarity"] = "Common"
                    e_dict = e

                if regi not in merged_regs:
                    merged_regs[regi] = e_dict
                else:
                    existing = merged_regs[regi]
                    for p in e_dict.get("photos", []):
                        if p not in existing["photos"]:
                            existing["photos"].append(p)
                    if not existing.get("note") and e_dict.get("note"):
                        existing["note"] = e_dict["note"]
                    if not existing.get("airport") and e_dict.get("airport"):
                        existing["airport"] = e_dict["airport"]
                    if not existing.get("date") and e_dict.get("date"):
                        existing["date"] = e_dict["date"]
            new_log_data[airline][aircraft_type] = list(merged_regs.values())
    log_data = new_log_data

def get_airline_logo_image(airline_name, size=(30, 30)):
    """Helper to load airline logo from airline_logos folder if it exists."""
    safe_name = "".join(c for c in airline_name if c.isalnum() or c in (' ', '_', '-')).strip()
    for ext in ['.png', '.jpg', '.jpeg', '.gif']:
        logo_path = os.path.join(LOGO_DIR, f"{safe_name}{ext}")
        if os.path.exists(logo_path):
            try:
                img = Image.open(logo_path)
                img.thumbnail(size)
                return ImageTk.PhotoImage(img)
            except Exception:
                pass
    return None

 
# ------------------ THEME TOGGLE ------------------ 

def toggle_theme():
    global is_dark_mode
    is_dark_mode = not is_dark_mode
    apply_theme()
    update_display()

def apply_theme():
    bg = "#1e1e1e" if is_dark_mode else "#f0f0f0"
    fg = "#ffffff" if is_dark_mode else "#000000"
    canvas_bg = "#121212" if is_dark_mode else "#f5f5f5"
    
    root.config(bg=bg)
    search_label.config(bg=bg, fg=fg)
    count_label.config(bg=bg, fg=fg)
    status_label.config(bg=bg, fg="#aaaaaa" if is_dark_mode else "gray")
    
    container.config(bg=bg)
    canvas.config(bg=canvas_bg)
    display_frame.config(bg=canvas_bg)
    btn_action_frame.config(bg=bg)
    top_bar_frame.config(bg=bg)
    
    theme_btn.config(text="☀️ Light Mode" if is_dark_mode else "🌙 Dark Mode", 
                     bg="#444444" if is_dark_mode else "#e0e0e0", 
                     fg=fg)


# ------------------ STATS DASHBOARD ------------------ 

def open_stats_popup():
    total_aircraft = 0
    total_photos = 0
    rarity_counts = Counter({r: 0 for r in RARITY_COLORS})
    airline_counts = Counter()
    type_counts = Counter()
    airport_counts = Counter()

    for airline, types in log_data.items():
        for aircraft_type, regs in types.items():
            for entry in regs:
                total_aircraft += 1
                total_photos += len(entry.get("photos", []))
                rarity = entry.get("rarity", "Common")
                rarity_counts[rarity] += 1
                airline_counts[airline] += 1
                type_counts[aircraft_type] += 1
                airport = entry.get("airport", "").strip()
                if airport:
                    airport_counts[airport] += 1

    popup = tk.Toplevel(root)
    popup.title("Spotting Statistics")
    popup.geometry("420x560")
    popup.resizable(False, False)
    popup.transient(root)
    popup.grab_set()

    bg = "#1e1e1e" if is_dark_mode else "#f0f0f0"
    card_bg = "#2d2d2d" if is_dark_mode else "#ffffff"
    fg = "#ffffff" if is_dark_mode else "#000000"
    popup.config(bg=bg)

    tk.Label(popup, text="📊 Spotting Statistics", font=("Arial", 14, "bold"), bg=bg, fg=fg).pack(pady=(12, 8))

    summary_frame = tk.Frame(popup, bg=card_bg, padx=12, pady=10, relief="solid", borderwidth=1)
    summary_frame.pack(fill="x", padx=15, pady=5)

    summary_text = (
        f"✈️ Unique Aircraft Logged: {total_aircraft}\n"
        f"📸 Total Photos: {total_photos}\n"
        f"🏢 Airlines Spotted: {len(airline_counts)}\n"
        f"🛫 Airports Visited: {len(airport_counts)}"
    )
    tk.Label(summary_frame, text=summary_text, font=("Arial", 10, "bold"), justify="left", bg=card_bg, fg=fg).pack(anchor="w")

    tk.Label(popup, text="Rarity Breakdown", font=("Arial", 11, "bold"), bg=bg, fg=fg).pack(anchor="w", padx=15, pady=(10, 2))
    rarity_frame = tk.Frame(popup, bg=card_bg, padx=10, pady=8, relief="solid", borderwidth=1)
    rarity_frame.pack(fill="x", padx=15, pady=2)

    for r_name, r_color in RARITY_COLORS.items():
        row_f = tk.Frame(rarity_frame, bg=card_bg)
        row_f.pack(fill="x", pady=1)
        tk.Label(row_f, text="  ", bg=r_color, width=2).pack(side="left", padx=(0, 6))
        tk.Label(row_f, text=f"{r_name}:", font=("Arial", 9), bg=card_bg, fg=fg).pack(side="left")
        tk.Label(row_f, text=str(rarity_counts[r_name]), font=("Arial", 9, "bold"), bg=card_bg, fg=fg).pack(side="right")

    top_frame = tk.Frame(popup, bg=bg)
    top_frame.pack(fill="both", expand=True, padx=15, pady=8)

    left_col = tk.Frame(top_frame, bg=card_bg, padx=8, pady=8, relief="solid", borderwidth=1)
    left_col.pack(side="left", fill="both", expand=True, padx=(0, 4))
    tk.Label(left_col, text="Top Airlines", font=("Arial", 10, "bold"), bg=card_bg, fg=fg).pack(anchor="w", pady=(0, 4))
    
    if airline_counts:
        for idx, (air, count) in enumerate(airline_counts.most_common(5), 1):
            tk.Label(left_col, text=f"{idx}. {air} ({count})", font=("Arial", 9), bg=card_bg, fg=fg, anchor="w").pack(fill="x")
    else:
        tk.Label(left_col, text="No data yet", font=("Arial", 9), bg=card_bg, fg="gray").pack(anchor="w")

    right_col = tk.Frame(top_frame, bg=card_bg, padx=8, pady=8, relief="solid", borderwidth=1)
    right_col.pack(side="right", fill="both", expand=True, padx=(4, 0))
    tk.Label(right_col, text="Top Aircraft Types", font=("Arial", 10, "bold"), bg=card_bg, fg=fg).pack(anchor="w", pady=(0, 4))

    if type_counts:
        for idx, (ac_type, count) in enumerate(type_counts.most_common(5), 1):
            tk.Label(right_col, text=f"{idx}. {ac_type} ({count})", font=("Arial", 9), bg=card_bg, fg=fg, anchor="w").pack(fill="x")
    else:
        tk.Label(right_col, text="No data yet", font=("Arial", 9), bg=card_bg, fg="gray").pack(anchor="w")

    tk.Button(popup, text="Close", command=popup.destroy, bg="#607d8b", fg="white", font=("Arial", 9, "bold")).pack(pady=10, ipadx=12)


# ------------------ ACHIEVEMENTS SYSTEM ------------------ 

def open_achievements_popup():
    total_aircraft = 0
    total_photos = 0
    airports = set()
    rare_or_better = 0

    for airline, types in log_data.items():
        for aircraft_type, regs in types.items():
            for entry in regs:
                total_aircraft += 1
                total_photos += len(entry.get("photos", []))
                airport = entry.get("airport", "").strip()
                if airport:
                    airports.add(airport.lower())
                rarity = entry.get("rarity", "Common")
                if rarity in ["Rare", "Legendary", "Mythical", "Unreal", "How"]:
                    rare_or_better += 1

    achievements = [
        ("First Flight 🛫", "Log your very first aircraft", total_aircraft >= 1),
        ("Shutterbug 📸", "Take a total of 10 or more photos", total_photos >= 10),
        ("Rare Find ✨", "Spot a Rare, Legendary, or Mythical aircraft", rare_or_better >= 1),
        ("Globetrotter 🌍", "Log aircraft from at least 3 different airports", len(airports) >= 3),
        ("Fleet Builder ✈️", "Log 10 unique aircraft", total_aircraft >= 10),
        ("Master Spotter 👑", "Log 25 unique aircraft", total_aircraft >= 25),
        ("Dedicated Archivist 📂", "Take 50 total photos across your fleet", total_photos >= 50)
    ]

    unlocked_count = sum(1 for _, _, unlocked in achievements if unlocked)

    popup = tk.Toplevel(root)
    popup.title("Achievements")
    popup.geometry("440x540")
    popup.resizable(False, False)
    popup.transient(root)
    popup.grab_set()

    bg = "#1e1e1e" if is_dark_mode else "#f0f0f0"
    card_bg = "#2d2d2d" if is_dark_mode else "#ffffff"
    fg = "#ffffff" if is_dark_mode else "#000000"
    popup.config(bg=bg)

    tk.Label(popup, text="🏆 Spotting Achievements", font=("Arial", 14, "bold"), bg=bg, fg=fg).pack(pady=(12, 4))
    tk.Label(popup, text=f"Unlocked: {unlocked_count} / {len(achievements)}", font=("Arial", 10, "bold"), bg=bg, fg="#FF9800" if is_dark_mode else "#e65100").pack(pady=(0, 8))

    container_frame = tk.Frame(popup, bg=bg)
    container_frame.pack(fill="both", expand=True, padx=15, pady=5)

    canvas_ach = tk.Canvas(container_frame, bg=bg, highlightthickness=0)
    scrollbar_ach = tk.Scrollbar(container_frame, orient="vertical", command=canvas_ach.yview)
    list_frame = tk.Frame(canvas_ach, bg=bg)

    list_frame.bind("<Configure>", lambda e: canvas_ach.configure(scrollregion=canvas_ach.bbox("all")))
    canvas_ach.create_window((0, 0), window=list_frame, anchor="nw")
    canvas_ach.configure(yscrollcommand=scrollbar_ach.set)

    canvas_ach.pack(side="left", fill="both", expand=True)
    scrollbar_ach.pack(side="right", fill="y")

    for title, desc, unlocked in achievements:
        status_bg = "#2e7d32" if unlocked else ( "#424242" if is_dark_mode else "#e0e0e0" )
        status_fg = "#ffffff" if unlocked else ( "#aaaaaa" if is_dark_mode else "#666666" )
        
        item_frame = tk.Frame(list_frame, bg=card_bg, padx=10, pady=8, relief="solid", borderwidth=1)
        item_frame.pack(fill="x", pady=4, padx=2)

        header_row = tk.Frame(item_frame, bg=card_bg)
        header_row.pack(fill="x")

        tk.Label(header_row, text=title, font=("Arial", 10, "bold"), bg=card_bg, fg=fg).pack(side="left")
        
        status_lbl = tk.Label(header_row, text=" UNLOCKED ✔ " if unlocked else " LOCKED 🔒 ", font=("Arial", 8, "bold"), bg=status_bg, fg=status_fg)
        status_lbl.pack(side="right")

        tk.Label(item_frame, text=desc, font=("Arial", 9), bg=card_bg, fg="#cccccc" if is_dark_mode else "#555555", anchor="w").pack(fill="x", pady=(2, 0))

    tk.Button(popup, text="Close", command=popup.destroy, bg="#607d8b", fg="white", font=("Arial", 9, "bold")).pack(pady=12, ipadx=12)


# ------------------ BACKUP FEATURE ------------------ 

def create_backup(): 
    backup_path = filedialog.asksaveasfilename( 
        defaultextension=".zip", 
        filetypes=[("Zip Archive", "*.zip")], 
        title="Save Backup As", 
        initialfile="aircraft_spotting_backup.zip" 
    ) 
    if not backup_path: 
        return 
     
    try: 
        with zipfile.ZipFile(backup_path, 'w', zipfile.ZIP_DEFLATED) as zipf: 
            if os.path.exists(DATA_FILE): 
                zipf.write(DATA_FILE, os.path.basename(DATA_FILE)) 
            if os.path.exists(PHOTO_DIR): 
                for root_dir, dirs, files in os.walk(PHOTO_DIR): 
                    for file in files: 
                        full_path = os.path.join(root_dir, file) 
                        rel_path = os.path.relpath(full_path, BASE_DIR) 
                        zipf.write(full_path, rel_path) 
            if os.path.exists(LOGO_DIR): 
                for root_dir, dirs, files in os.walk(LOGO_DIR): 
                    for file in files: 
                        full_path = os.path.join(root_dir, file) 
                        rel_path = os.path.relpath(full_path, BASE_DIR) 
                        zipf.write(full_path, rel_path) 
                         
        messagebox.showinfo("Success", "Backup created successfully!", parent=root) 
        status_var.set("Backup created successfully ✔") 
    except Exception as e: 
        messagebox.showerror("Error", f"Failed to create backup:\n{e}", parent=root) 

 
# ------------------ ADD AIRCRAFT ------------------ 

def open_add_popup(): 
    popup = tk.Toplevel(root) 
    popup.title("Add Aircraft") 
    popup.resizable(False, False) 
    popup.transient(root) 
    popup.grab_set() 

    airline_var_popup = tk.StringVar() 
    type_var_popup = tk.StringVar() 
    regi_var_popup = tk.StringVar() 
    airport_var_popup = tk.StringVar() 
    date_var_popup = tk.StringVar() 
    rarity_var_popup = tk.StringVar(value="Common") 
    note_var_popup = tk.StringVar() 
     
    selected_photo_paths = [] 
    photos_label_var = tk.StringVar(value="No photos selected") 

    tk.Label(popup, text="Airline").grid(row=0, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=airline_var_popup, width=30).grid(row=0, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Aircraft Type").grid(row=1, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=type_var_popup, width=30).grid(row=1, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Registration").grid(row=2, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=regi_var_popup, width=30).grid(row=2, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Airport Taken At").grid(row=3, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=airport_var_popup, width=30).grid(row=3, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Date Taken").grid(row=4, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=date_var_popup, width=30).grid(row=4, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Rarity").grid(row=5, column=0, padx=5, pady=5, sticky="w") 
    rarity_dropdown = ttk.Combobox(popup, textvariable=rarity_var_popup, values=list(RARITY_COLORS.keys()), state="readonly", width=28) 
    rarity_dropdown.grid(row=5, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Note (optional)").grid(row=6, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=note_var_popup, width=30).grid(row=6, column=1, padx=5, pady=5) 

    def choose_photos(): 
        nonlocal selected_photo_paths 
        paths = filedialog.askopenfilenames( 
            title="Select Photos", 
            filetypes=[("Image Files", "*.png *.jpg *.jpeg *.gif *.bmp")] 
        ) 
        if paths: 
            selected_photo_paths = list(paths) 
            photos_label_var.set(f"{len(selected_photo_paths)} photo(s) selected") 

    tk.Button(popup, text="Choose Photos", command=choose_photos).grid(row=7, column=0, padx=5, pady=5, sticky="ew") 
    tk.Label(popup, textvariable=photos_label_var).grid(row=7, column=1, padx=5, pady=5, sticky="w") 

    def submit(): 
        airline = airline_var_popup.get().strip() 
        aircraft_type = type_var_popup.get().strip() 
        regi = regi_var_popup.get().strip() 
        airport = airport_var_popup.get().strip() 
        date_taken = date_var_popup.get().strip() 
        rarity = rarity_var_popup.get().strip() 
        note = note_var_popup.get().strip() 

        if not airline or not aircraft_type or not regi: 
            messagebox.showwarning("Missing Info", "Please fill required fields (Airline, Type, Registration)", parent=popup) 
            return 

        if airline not in log_data: 
            log_data[airline] = {} 
        if aircraft_type not in log_data[airline]: 
            log_data[airline][aircraft_type] = [] 

        existing_entry = None
        for entry in log_data[airline][aircraft_type]:
            if entry.get("registration", "").strip().lower() == regi.lower():
                existing_entry = entry
                break

        saved_photos = [] 
        for idx, photo_path in enumerate(selected_photo_paths): 
            ext = os.path.splitext(photo_path)[1] 
            saved_name = f"{regi}_{len(existing_entry.get('photos', [])) + idx + 1 if existing_entry else idx+1}{ext}" 
            saved_path = os.path.join(PHOTO_DIR, saved_name) 
            shutil.copy(photo_path, saved_path) 
            saved_photos.append(saved_path) 

        if existing_entry:
            existing_entry["photos"].extend(saved_photos)
            if note: existing_entry["note"] = note
            if airport: existing_entry["airport"] = airport
            if date_taken: existing_entry["date"] = date_taken
            existing_entry["rarity"] = rarity
        else:
            log_data[airline][aircraft_type].append({ 
                "registration": regi, 
                "note": note, 
                "photos": saved_photos, 
                "airport": airport, 
                "date": date_taken, 
                "rarity": rarity 
            }) 

        save_data() 
        update_display() 
        popup.destroy() 

    tk.Button(popup, text="Submit", command=submit, bg="#4CAF50", fg="white", font=("Arial", 10, "bold")).grid(row=8, columnspan=2, pady=15, ipadx=10) 


# ------------------ EDIT AIRCRAFT POPUP ------------------ 

def open_edit_popup(entry, current_airline, current_type, parent_popup): 
    popup = tk.Toplevel(root) 
    popup.title("Edit Aircraft Details") 
    popup.resizable(False, False) 
    popup.transient(root) 
    popup.grab_set() 

    airline_var_popup = tk.StringVar(value=current_airline) 
    type_var_popup = tk.StringVar(value=current_type) 
    regi_var_popup = tk.StringVar(value=entry.get("registration", "")) 
    airport_var_popup = tk.StringVar(value=entry.get("airport", "")) 
    date_var_popup = tk.StringVar(value=entry.get("date", "")) 
    rarity_var_popup = tk.StringVar(value=entry.get("rarity", "Common")) 
    note_var_popup = tk.StringVar(value=entry.get("note", "")) 
     
    selected_photo_paths = [] 
    existing_photos = entry.get("photos", []) 
    photos_label_var = tk.StringVar(value=f"{len(existing_photos)} existing photo(s)") 

    tk.Label(popup, text="Airline").grid(row=0, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=airline_var_popup, width=30).grid(row=0, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Aircraft Type").grid(row=1, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=type_var_popup, width=30).grid(row=1, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Registration").grid(row=2, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=regi_var_popup, width=30).grid(row=2, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Airport Taken At").grid(row=3, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=airport_var_popup, width=30).grid(row=3, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Date Taken").grid(row=4, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=date_var_popup, width=30).grid(row=4, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Rarity").grid(row=5, column=0, padx=5, pady=5, sticky="w") 
    rarity_dropdown = ttk.Combobox(popup, textvariable=rarity_var_popup, values=list(RARITY_COLORS.keys()), state="readonly", width=28) 
    rarity_dropdown.grid(row=5, column=1, padx=5, pady=5) 

    tk.Label(popup, text="Note (optional)").grid(row=6, column=0, padx=5, pady=5, sticky="w") 
    tk.Entry(popup, textvariable=note_var_popup, width=30).grid(row=6, column=1, padx=5, pady=5) 

    def choose_more_photos(): 
        nonlocal selected_photo_paths 
        paths = filedialog.askopenfilenames( 
            title="Select Additional Photos", 
            filetypes=[("Image Files", "*.png *.jpg *.jpeg *.gif *.bmp")] 
        ) 
        if paths: 
            selected_photo_paths.extend(paths) 
            photos_label_var.set(f"{len(existing_photos) + len(selected_photo_paths)} photo(s) total") 

    tk.Button(popup, text="Add More Photos", command=choose_more_photos).grid(row=7, column=0, padx=5, pady=5, sticky="ew") 
    tk.Label(popup, textvariable=photos_label_var).grid(row=7, column=1, padx=5, pady=5, sticky="w") 

    def submit_edit(): 
        new_airline = airline_var_popup.get().strip() 
        new_aircraft_type = type_var_popup.get().strip() 
        new_regi = regi_var_popup.get().strip() 
        new_airport = airport_var_popup.get().strip() 
        new_date_taken = date_var_popup.get().strip() 
        new_rarity = rarity_var_popup.get().strip() 
        new_note = note_var_popup.get().strip() 

        if not new_airline or not new_aircraft_type or not new_regi: 
            messagebox.showwarning("Missing Info", "Please fill required fields (Airline, Type, Registration)", parent=popup) 
            return 

        saved_new_photos = [] 
        for idx, photo_path in enumerate(selected_photo_paths): 
            ext = os.path.splitext(photo_path)[1] 
            saved_name = f"{new_regi}_{len(existing_photos) + idx + 1}{ext}" 
            saved_path = os.path.join(PHOTO_DIR, saved_name) 
            shutil.copy(photo_path, saved_path) 
            saved_new_photos.append(saved_path) 

        all_photos = existing_photos + saved_new_photos 

        try: 
            log_data[current_airline][current_type].remove(entry) 
            if not log_data[current_airline][current_type]: 
                del log_data[current_airline][current_type] 
            if not log_data[current_airline]: 
                del log_data[current_airline] 
        except Exception: 
            pass 

        if new_airline not in log_data: 
            log_data[new_airline] = {} 
        if new_aircraft_type not in log_data[new_airline]: 
            log_data[new_airline][new_aircraft_type] = [] 

        entry["registration"] = new_regi 
        entry["note"] = new_note 
        entry["photos"] = all_photos 
        entry["airport"] = new_airport 
        entry["date"] = new_date_taken 
        entry["rarity"] = new_rarity 

        log_data[new_airline][new_aircraft_type].append(entry) 

        save_data() 
        normalize_and_merge_data()
        update_display() 
        popup.destroy() 
        parent_popup.destroy() 

    tk.Button(popup, text="Save Changes", command=submit_edit, bg="#4CAF50", fg="white", font=("Arial", 10, "bold")).grid(row=8, columnspan=2, pady=15, ipadx=10) 

 
# ------------------ AIRCRAFT DETAIL POPUP (WITH LOGO & MULTI-PHOTO VIEWER) ------------------ 

def open_aircraft_detail_popup(entry, airline, aircraft_type): 
    registration = entry.get("registration", "") 
    note = entry.get("note", "") 
    airport = entry.get("airport", "Unknown") 
    date_taken = entry.get("date", "Unknown") 
    rarity = entry.get("rarity", "Common") 
    photos = entry.get("photos", []) 

    popup = tk.Toplevel(root) 
    popup.title(f"Aircraft Details - {registration}") 
    popup.geometry("500x820") 
    popup.resizable(False, False) 
    popup.transient(root) 
    popup.grab_set() 

    # Header frame for Airline Logo + Title
    header_frame = tk.Frame(popup)
    header_frame.pack(fill="x", padx=15, pady=(10, 5))

    logo_img = get_airline_logo_image(airline, size=(45, 45))
    if logo_img:
        if not hasattr(popup, "logo_ref"): popup.logo_ref = []
        popup.logo_ref.append(logo_img)
        logo_lbl = tk.Label(header_frame, image=logo_img)
        logo_lbl.pack(side="left", padx=(0, 8))
    else:
        tk.Label(header_frame, text="✈️", font=("Arial", 18)).pack(side="left", padx=(0, 8))

    tk.Label(header_frame, text=f"{airline}\n{aircraft_type}", font=("Arial", 11, "bold"), justify="left").pack(side="left")

    current_photo_idx = 0 
    img_lbl = tk.Label(popup) 
    img_lbl.pack(padx=10, pady=5) 

    def load_current_image(): 
        if photos and 0 <= current_photo_idx < len(photos) and os.path.exists(photos[current_photo_idx]): 
            img = Image.open(photos[current_photo_idx]) 
            img.thumbnail((450, 260)) 
            photo = ImageTk.PhotoImage(img) 
            img_lbl.config(image=photo) 
            img_lbl.image = photo 
        else: 
            img_lbl.config(image="", text="No photo available") 

    load_current_image() 

    if len(photos) > 1: 
        nav_frame = tk.Frame(popup) 
        nav_frame.pack(pady=2) 

        def prev_photo(): 
            nonlocal current_photo_idx 
            if current_photo_idx > 0: 
                current_photo_idx -= 1 
                load_current_image() 
                photo_count_lbl.config(text=f"Photo {current_photo_idx + 1} of {len(photos)}") 

        def next_photo(): 
            nonlocal current_photo_idx 
            if current_photo_idx < len(photos) - 1: 
                current_photo_idx += 1 
                load_current_image() 
                photo_count_lbl.config(text=f"Photo {current_photo_idx + 1} of {len(photos)}") 

        tk.Button(nav_frame, text="◀ Prev", command=prev_photo).pack(side="left", padx=5) 
        photo_count_lbl = tk.Label(nav_frame, text=f"Photo 1 of {len(photos)}", font=("Arial", 9)) 
        photo_count_lbl.pack(side="left", padx=5) 
        tk.Button(nav_frame, text="Next ▶", command=next_photo).pack(side="left", padx=5) 

    info_text = ( 
        f"Registration: {registration}\n" 
        f"Airport: {airport if airport else 'N/A'}\n" 
        f"Date Taken: {date_taken if date_taken else 'N/A'}\n" 
        f"Rarity: {rarity}\n" 
        f"Note: {note if note else 'None'}\n" 
        f"Total Photos: {len(photos)}" 
    ) 
    tk.Label(popup, text=info_text, font=("Arial", 10), justify="left", bg="#f0f0f0", padx=10, pady=8, relief="solid", borderwidth=1).pack(padx=15, pady=5, fill="x") 

    def open_fr24(): 
        encoded_reg = urllib.parse.quote(registration) 
        fr24_url = f"https://www.flightradar24.com/data/aircraft/{encoded_reg}" 
        webbrowser.open(fr24_url) 

    def delete_entry(): 
        if messagebox.askyesno("Confirm Delete", f"Are you sure you want to delete registration {registration}?", parent=popup): 
            try: 
                log_data[airline][aircraft_type].remove(entry) 
                if not log_data[airline][aircraft_type]: 
                    del log_data[airline][aircraft_type] 
                if not log_data[airline]: 
                    del log_data[airline] 
                save_data() 
                update_display() 
                popup.destroy() 
            except Exception as e: 
                messagebox.showerror("Error", f"Failed to delete entry:\n{e}", parent=popup) 

    btn_frame = tk.Frame(popup) 
    btn_frame.pack(pady=8) 

    tk.Button(btn_frame, text="🔍 Flightradar24", command=open_fr24, bg="#ff6600", fg="white", font=("Arial", 9, "bold")).pack(side="left", padx=5) 
    tk.Button(btn_frame, text="✏️ Edit Details", command=lambda: open_edit_popup(entry, airline, aircraft_type, popup), bg="#2196F3", fg="white", font=("Arial", 9, "bold")).pack(side="left", padx=5) 
    tk.Button(btn_frame, text="🗑️ Delete Entry", command=delete_entry, bg="#f44336", fg="white", font=("Arial", 9, "bold")).pack(side="left", padx=5) 

 
# ------------------ MAP GENERATOR (OPTIONAL) ------------------ 

def open_interactive_map(): 
    spotting_points = [] 
    for airline, types in log_data.items(): 
        for aircraft_type, regs in types.items(): 
            for entry in regs: 
                airport = entry.get("airport", "").strip() 
                if airport: 
                    spotting_points.append({ 
                        "airport": airport, 
                        "airline": airline, 
                        "type": aircraft_type, 
                        "registration": entry.get("registration", ""), 
                        "date": entry.get("date", ""), 
                        "rarity": entry.get("rarity", "Common") 
                    }) 

    if not spotting_points: 
        messagebox.showinfo("No Location Data", "No airports recorded yet! Add an airport name when logging aircraft.") 
        return 

    html_content = f"""<!DOCTYPE html> 
<html> 
<head> 
    <title>Aircraft Spotting Map</title> 
    <meta charset="utf-8" /> 
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" /> 
    <style> 
        body {{ margin: 0; padding: 0; font-family: Arial, sans-serif; }} 
        #map {{ width: 100vw; height: 100vh; }} 
        .header-title {{ position: absolute; top: 10px; left: 50px; z-index: 1000; background: white; padding: 10px 15px; border-radius: 5px; box-shadow: 0 2px 5px rgba(0,0,0,0.3); font-weight: bold; }} 
    </style> 
</head> 
<body> 
    <div class="header-title">✈️ Aircraft Spotting Map</div> 
    <div id="map"></div> 
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script> 
    <script> 
        var map = L.map('map').setView([51.505, -0.09], 3); 
        L.tileLayer('https://{{s}}.tile.openstreetmap.org/{{z}}/{{x}}/{{y}}.png', {{ 
            maxZoom: 19, 
            attribution: '© OpenStreetMap contributors' 
        }}).addTo(map); 

        var spottingData = {json.dumps(spotting_points)}; 

        async function plotAirports() {{ 
            let bounds = []; 
            for (let item of spottingData) {{ 
                try {{ 
                    let response = await fetch('https://nominatim.openstreetmap.org/search?format=json&q=' + encodeURIComponent(item.airport)); 
                    let data = await response.json(); 
                    if (data && data.length > 0) {{ 
                        let lat = parseFloat(data[0].lat); 
                        let lon = parseFloat(data[0].lon); 
                        bounds.push([lat, lon]); 

                        let popupContent = `<b>Airport:</b> ${{item.airport}}<br>` + 
                                           `<b>Airline:</b> ${{item.airline}}<br>` + 
                                           `<b>Type:</b> ${{item.type}}<br>` + 
                                           `<b>Registration:</b> ${{item.registration}}<br>` + 
                                           `<b>Date:</b> ${{item.date}}<br>` + 
                                           `<b>Rarity:</b> ${{item.rarity}}`; 

                        L.marker([lat, lon]).addTo(map).bindPopup(popupContent); 
                    }} 
                }} catch (e) {{ 
                    console.error("Geocoding error for: " + item.airport, e); 
                }} 
            }} 
            if (bounds.length > 0) {{ 
                map.fitBounds(bounds, {{ padding: [50, 50] }}); 
            }} 
        }} 
        plotAirports(); 
    </script> 
</body> 
</html> 
""" 

    with open(MAP_FILE, "w", encoding="utf-8") as f: 
        f.write(html_content) 

    webbrowser.open("file://" + os.path.abspath(MAP_FILE)) 
    status_var.set("Interactive map opened in browser ✔") 

 
# ------------------ INFO BUTTON ------------------ 

def show_info(): 
    messagebox.showinfo( 
        "Info", 
        "Aircraft Spotting Log Manager\nClick any aircraft card to view all photos, edit details, delete entries, or open Flightradar24! " 
       
       
        "How to use airline logos:The app automatically creates a folder named airline_logos right next to your script and photos/ folder, Drop image files into airline_logos/ named after your airlines (for example: British Airways.png, Delta.png, Emirates.jpg), Whenever an aircraft is logged with that airline name, its logo will show up on its card thumbnail and detail popup!"
    ) 

 
# ------------------ DISPLAY ------------------ 

def clear_display(): 
    for widget in display_frame.winfo_children(): 
        widget.destroy() 

def update_display(): 
    clear_display() 
    normalize_and_merge_data()
    filter_text = search_var.get().lower() if search_var.get() else "" 

    total_photos = sum(len(e.get("photos", [])) for types in log_data.values() for regs in types.values() for e in regs) 
    count_label.config(text=f"Total photos logged: {total_photos}") 

    if not hasattr(root, "main_thumbnails"): 
        root.main_thumbnails = [] 
    if not hasattr(root, "logo_thumbnails"): 
        root.logo_thumbnails = []
    root.main_thumbnails.clear() 
    root.logo_thumbnails.clear()

    all_entries = [] 
    for airline, types in log_data.items(): 
        for aircraft_type, regs in types.items(): 
            for entry in regs: 
                regi = entry.get("registration", "").lower() 
                note = entry.get("note", "").lower() 
                airport = entry.get("airport", "").lower() 

                if filter_text: 
                    match = (filter_text in regi or  
                             filter_text in note or  
                             filter_text in airport or  
                             filter_text in airline.lower() or  
                             filter_text in aircraft_type.lower()) 
                    if not match: 
                        continue 

                all_entries.append({ 
                    "entry": entry, 
                    "airline": airline, 
                    "type": aircraft_type 
                }) 

    columns = 4 
    for idx, item in enumerate(all_entries): 
        row = idx // columns 
        col = idx % columns 

        try: 
            entry = item["entry"] 
            airline = item["airline"]
            photos = entry.get("photos", []) 
            first_photo = photos[0] if photos and os.path.exists(photos[0]) else None 

            rarity = entry.get("rarity", "Common") 
            bg_color = RARITY_COLORS.get(rarity, "#d3d3d3") 

            card_frame = tk.Frame(display_frame, bg=bg_color, padx=3, pady=3) 
            card_frame.grid(row=row, column=col, padx=6, pady=6, sticky="nsew") 

            # Inner content frame to hold Logo/Badge and Image Button
            inner_card = tk.Frame(card_frame, bg=bg_color)
            inner_card.pack(fill="both", expand=True)

            # Small top badge for Airline Logo if available
            logo_img = get_airline_logo_image(airline, size=(24, 24))
            if logo_img:
                root.logo_thumbnails.append(logo_img)
                badge_lbl = tk.Label(inner_card, image=logo_img, bg=bg_color)
                badge_lbl.pack(anchor="ne", padx=2, pady=2)

            if first_photo: 
                img = Image.open(first_photo) 
                img.thumbnail((120, 90)) 
                thumb_photo = ImageTk.PhotoImage(img) 
                root.main_thumbnails.append(thumb_photo) 

                thumb_btn = tk.Button( 
                    inner_card, 
                    image=thumb_photo, 
                    command=lambda ent=entry, a=airline, t=item["type"]: open_aircraft_detail_popup(ent, a, t), 
                    relief="flat", 
                    cursor="hand2" 
                ) 
                thumb_btn.pack(pady=(0, 2)) 
            else: 
                thumb_btn = tk.Button( 
                    inner_card, 
                    text=entry.get("registration", "No Photo"), 
                    width=14, height=5, 
                    command=lambda ent=entry, a=airline, t=item["type"]: open_aircraft_detail_popup(ent, a, t), 
                    relief="flat", 
                    cursor="hand2" 
                ) 
                thumb_btn.pack(pady=(0, 2)) 
        except Exception: 
            pass 

 
# ------------------ GUI ------------------ 

root = tk.Tk() 
root.title("Aircraft Spotting Log") 
root.geometry("620x800") 

status_var = tk.StringVar() 
search_var = tk.StringVar() 

top_bar_frame = tk.Frame(root)
top_bar_frame.pack(fill="x", padx=10, pady=(10,0))

search_label = tk.Label(top_bar_frame, text="Search:", font=("Arial", 10))
search_label.pack(side="left", anchor="w")

theme_btn = tk.Button(top_bar_frame, text="🌙 Dark Mode", command=toggle_theme, font=("Arial", 9, "bold"), cursor="hand2")
theme_btn.pack(side="right", anchor="e")

search_entry = tk.Entry(root, textvariable=search_var) 
search_entry.pack(fill="x", padx=10, pady=5) 
search_var.trace_add("write", lambda *args: update_display()) 

btn_action_frame = tk.Frame(root) 
btn_action_frame.pack(pady=5) 

tk.Button(btn_action_frame, text="+ Add Aircraft", command=open_add_popup, bg="#4CAF50", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=4) 
tk.Button(btn_action_frame, text="💾 Backup", command=create_backup, bg="#9c27b0", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=4) 
tk.Button(btn_action_frame, text="🗺️ Map", command=open_interactive_map, bg="#2196F3", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=4) 
tk.Button(btn_action_frame, text="📊 Stats", command=open_stats_popup, bg="#FF9800", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=4)
tk.Button(btn_action_frame, text="🏆 Achievements", command=open_achievements_popup, bg="#e91e63", fg="white", font=("Arial", 10, "bold")).pack(side="left", padx=4)

count_label = tk.Label(root, text="Total photos logged: 0", font=("Arial", 10, "bold")) 
count_label.pack(pady=2) 

container = tk.Frame(root) 
container.pack(padx=10, pady=10, fill="both", expand=True) 

canvas = tk.Canvas(container, bg="#f5f5f5") 
scrollbar = tk.Scrollbar(container, orient="vertical", command=canvas.yview)  
display_frame = tk.Frame(canvas, bg="#f5f5f5") 

display_frame.bind( 
    "<Configure>", 
    lambda e: canvas.configure(scrollregion=canvas.bbox("all")) 
) 

canvas.create_window((0, 0), window=display_frame, anchor="nw") 
canvas.configure(yscrollcommand=scrollbar.set) 

canvas.pack(side="left", fill="both", expand=True) 
scrollbar.pack(side="right", fill="y") 

status_label = tk.Label(root, textvariable=status_var, anchor="w", fg="gray") 
status_label.pack(fill="x", padx=10, pady=2) 

info_button = tk.Button(root, text="ℹ️", command=show_info) 
info_button.place(relx=1.0, rely=1.0, anchor="se", x=-10, y=-10) 

load_data() 
root.mainloop()
