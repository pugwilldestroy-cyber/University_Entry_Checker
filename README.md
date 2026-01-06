# University_Entry_Checker
This is a project which checks 3 specifications for university entry

import tkinter as tk
from tkinter import messagebox


# Eligibility logic (non-discriminatory)
def check_eligibility(age, gpa):
    try:
        age = int(age)
        gpa = float(gpa)
        race = entry_race.get()
    except ValueError:
        return None
    return age >= 18 and gpa >= 2.5 and race != "white" and race != "White"


# create the main window
root = tk.Tk()

# window properties
root.title("Eligibility Checker")
root.geometry("320x240")

# header
label = tk.Label(root, text="Eligibility Checker", font=("Arial", 16))
label.pack(pady=10)

# input frame
frame = tk.Frame(root)
frame.pack(pady=5)

tk.Label(frame, text="Age:").grid(row=0, column=0, sticky="e", padx=5, pady=2)
entry_age = tk.Entry(frame)
entry_age.grid(row=0, column=1, pady=2)

tk.Label(frame, text="GPA:").grid(row=1, column=0, sticky="e", padx=5, pady=2)
entry_gpa = tk.Entry(frame)
entry_gpa.grid(row=1, column=1, pady=2)

tk.Label(frame, text="Race:").grid(row=2, column=0, sticky="e", padx=5, pady=2)
entry_race = tk.Entry(frame)
entry_race.grid(row=2, column=1, pady=2)


def on_check():
    age_val = entry_age.get()
    gpa_val = entry_gpa.get()
    result = check_eligibility(age_val, gpa_val)
    if result is None:
        messagebox.showerror("Invalid input", "Please enter a valid integer for age and a number for GPA.")
        return
    if result:
        messagebox.showinfo("Result", "Eligible")
    else:
        messagebox.showinfo("Result", "Not eligible")



btn_check = tk.Button(root, text="Check Eligibility", command=on_check)
btn_check.pack(pady=10)

root.mainloop()

