import tkinter as tk
from tkinter import ttk, messagebox
import random
import json
import os

# --- Данные ---
AUTHOR_NAME = "Ярослав"
AUTHOR_SURNAME = "Лутов"

tasks = {
    "учёба": ["Прочитать статью", "Посмотреть лекцию", "Решить задачу"],
    "спорт": ["Сделать зарядку", "Пробежать 1 км", "Подтянуться 5 раз"],
    "работа": ["Написать отчёт", "Провести встречу", "Оптимизировать код"]
}

HISTORY_FILE = "history.json"
history = []

# --- Функции ---
def load_history():
    """Загружает историю с обработкой ошибок."""
    global history
    try:
        if os.path.exists(HISTORY_FILE):
            with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                history = json.load(f)
                update_history_display()
        else:
            history = []
    except (json.JSONDecodeError, OSError) as e:
        messagebox.showerror("Ошибка чтения", f"Не удалось загрузить историю: {e}")
        history = []

def save_history():
    """Сохраняет историю с обработкой ошибок."""
    try:
        with open(HISTORY_FILE, "w", encoding="utf-8") as f:
            json.dump(history, f, ensure_ascii=False, indent=2)
    except OSError as e:
        messagebox.showerror("Ошибка записи", f"Не удалось сохранить историю: {e}")

def update_history_display():
    history_box.delete(0, tk.END)
    for task in history:
        history_box.insert(tk.END, task)

def generate_random_task():
    all_tasks = [t for sublist in tasks.values() for t in sublist]
    if not all_tasks:
        messagebox.showwarning("Пустой список", "Нет доступных задач для генерации.")
        return
    task = random.choice(all_tasks)
    history.append(task)
    update_history_display()
    save_history()

def generate_filtered_task():
    category = category_var.get()
    filtered = tasks.get(category)
    if not filtered:
        messagebox.showwarning("Пустая категория", f"Отсутствуют задачи в категории: {category}")
        return
    task = random.choice(filtered)
    history.append(task)
    update_history_display()
    save_history()

def add_custom_task():
    new_task = entry_task.get().strip()
    selected_category = category_var.get()
    
    # Расширенная валидация
    if not new_task:
        messagebox.showerror("Ошибка ввода", "Поле задачи не может быть пустым.")
        return
    
    tasks[selected_category].append(new_task)
    entry_task.delete(0, tk.END)
    messagebox.showinfo("Успех", f"Задача добавлена в категорию '{selected_category}'.")


# --- GUI ---
root = tk.Tk()
root.title(f"Random Task Generator (Автор: {AUTHOR_SURNAME} {AUTHOR_NAME})")
root.geometry("500x550")
root.resizable(False, False)

# Генерация случайной задачи
btn_random = tk.Button(
    root,
    text="🎲 Сгенерировать случайную задачу",
    command=generate_random_task,
    font=("Arial", 12),
)
btn_random.pack(pady=10)

# Фильтр по категории
category_var = tk.StringVar(value="работа")
ttk.Label(root, text="Выберите категорию:", font=("Arial", 10)).pack(pady=(10,0))
category_dropdown = ttk.Combobox(
    root,
    textvariable=category_var,
    values=list(tasks.keys()),
    state="readonly",
)
category_dropdown.pack(pady=5)
btn_filtered = tk.Button(
    root,
    text="🎯 Сгенерировать по категории",
    command=generate_filtered_task,
)
btn_filtered.pack(pady=10)

# Добавление новой задачи
frame_add = tk.Frame(root)
frame_add.pack(pady=10, padx=20, fill=tk.X)
ttk.Label(frame_add, text="Новая задача:", font=("Arial", 10)).pack(side=tk.LEFT)
entry_task = ttk.Entry(frame_add, width=30)
entry_task.pack(side=tk.LEFT, padx=5, expand=True, fill=tk.X)
ttk.Button(frame_add, text="➕ Добавить", command=add_custom_task).pack(side=tk.LEFT)

# История задач
ttk.Label(root, text="История:", font=("Arial", 10, "bold")).pack(pady=(20,5))
history_box = tk.Listbox(root, width=55, height=12)
history_box.pack(pady=5)

load_history()
root.mainloop()
