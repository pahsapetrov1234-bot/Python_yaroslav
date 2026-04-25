import tkinter as tk
from tkinter import ttk, messagebox
import requests
import json
import os
from datetime import datetime

# --- Конфигурация ---
API_KEY = "a02b2df30bd32670c7dbb6b4"
HISTORY_FILE = "history.json"
AUTHOR_NAME = "Ярослав"
AUTHOR_SURNAME = "Лутов"

# --- Валидация ---
def is_valid_amount(value):
    """Проверяет, является ли ввод положительным числом."""
    try:
        amount = float(value)
        return amount > 0
    except ValueError:
        return False

# --- Работа с API и историей ---
def convert_currency():
    amount_str = entry_amount.get()
    from_curr = combo_from.get()
    to_curr = combo_to.get()

    # Валидация ввода (сумма должна быть положительным числом)
    if not is_valid_amount(amount_str):
        messagebox.showerror("Ошибка ввода", "Пожалуйста, введите корректную сумму (положительное число).")
        return

    if from_curr == to_curr:
        messagebox.showinfo("Информация", "Выбраны одинаковые валюты. Конвертация не требуется.")
        return

    url = f"https://v6.exchangerate-api.com/v6/{API_KEY}/pair/{from_curr}/{to_curr}"
    
    try:
        response = requests.get(url)
        response.raise_for_status() # Проверка на HTTP-ошибки (404, 500)
        
        data = response.json()
        
        # Обработка ошибок API
        if data.get('result') == 'error':
            messagebox.showerror("Ошибка API", f"Не удалось получить данные: {data.get('error-type', 'Неизвестная ошибка')}")
            return

        rate = data['conversion_rate']
        amount = float(amount_str)
        result = amount * rate

        # Отображение результата
        result_label.config(text=f"Результат: {result:.2f} {to_curr}")
        
        # Сохранение в историю
        save_to_history(amount, from_curr, to_curr, result)
        
    except requests.exceptions.RequestException as e:
        messagebox.showerror("Ошибка сети", f"Проверьте подключение к интернету и API-ключ.\n{str(e)}")

def save_to_history(amount, from_curr, to_curr, result):
    """Сохраняет операцию в JSON-файл с обработкой ошибок."""
    entry = {
        "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "amount": amount,
        "from": from_curr,
        "to": to_curr,
        "result": f"{result:.2f}"
    }
    try:
        if os.path.exists(HISTORY_FILE):
            with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                history = json.load(f)
        else:
            history = []
            
        history.append(entry)
        
        with open(HISTORY_FILE, "w", encoding="utf-8") as f:
            json.dump(history, f, ensure_ascii=False, indent=2)
            
    except (json.JSONDecodeError, OSError) as e:
        messagebox.showwarning("История", f"Не удалось сохранить операцию в историю: {e}")

def load_history():
    """Загружает историю из JSON-файла с обработкой ошибок."""
    try:
        if os.path.exists(HISTORY_FILE):
            with open(HISTORY_FILE, "r", encoding="utf-8") as f:
                history = json.load(f)
                for item in history:
                    history_tree.insert('', 'end', values=(
                        item['timestamp'],
                        item['amount'],
                        item['from'],
                        item['to'],
                        item['result']
                    ))
    except (json.JSONDecodeError, OSError) as e:
        messagebox.showerror("Ошибка загрузки", f"Не удалось загрузить историю: {e}")

# --- GUI ---
root = tk.Tk()
root.title(f"Currency Converter (Автор: {AUTHOR_SURNAME} {AUTHOR_NAME})")
root.geometry("700x450")
root.resizable(False, False)

# Основной фрейм для виджетов
main_frame = ttk.Frame(root, padding="10")
main_frame.pack(fill=tk.BOTH, expand=True)

# Строка 1: Сумма и Валюта "ИЗ"
ttk.Label(main_frame, text="Сумма:").grid(row=0, column=0, padx=5, pady=5, sticky="e")
entry_amount = ttk.Entry(main_frame, width=20)
entry_amount.grid(row=0, column=1, padx=5, pady=5)
entry_amount.insert(0, "100")

ttk.Label(main_frame, text="Из:").grid(row=0, column=2, padx=(20, 5), pady=5, sticky="e")
combo_from = ttk.Combobox(main_frame, values=["USD", "EUR", "RUB", "GBP"], state="readonly", width=5)
combo_from.grid(row=0, column=3, padx=5, pady=5)
combo_from.current(2) # RUB по умолчанию

# Строка 1: Валюта "В"
ttk.Label(main_frame, text="В:").grid(row=0, column=4, padx=(20, 5), pady=5, sticky="e")
combo_to = ttk.Combobox(main_frame, values=["USD", "EUR", "RUB", "GBP"], state="readonly", width=5)
combo_to.grid(row=0, column=5, padx=5, pady=5)
combo_to.current(1) # EUR по умолчанию

# Кнопка конвертации
btn_convert = ttk.Button(main_frame, text="Конвертировать", command=convert_currency)
btn_convert.grid(row=0, column=6, padx=(20, 5), pady=5)

# Результат
result_label = ttk.Label(main_frame, text="Результат: ", font=('Arial', 12))
result_label.grid(row=1, column=0, columnspan=7, pady=(10, 20))

# Таблица истории
history_tree = ttk.Treeview(main_frame, columns=("Время", "Сумма", "Из", "В", "Результат"), show='headings')
history_tree.heading("Время", text="Время")
history_tree.heading("Сумма", text="Сумма")
history_tree.heading("Из", text="Из")
history_tree.heading("В", text="В")
history_tree.heading("Результат", text="Результат")

history_tree.column("Время", width=150)
history_tree.column("Сумма", width=80)
history_tree.column("Из", width=60)
history_tree.column("В", width=60)
history_tree.column("Результат", width=100)

history_tree.grid(row=2, column=0, columnspan=7, sticky="nsew")

# Настройка веса сетки для растягивания таблицы
main_frame.grid_rowconfigure(2, weight=1)
main_frame.grid_columnconfigure(6, weight=1)

# Загрузка истории при старте
load_history()

root.mainloop()
