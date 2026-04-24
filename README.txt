1. Установка библиотек
pip install tkcalendar
2. Код приложения
import tkinter as tk
from tkinter import ttk, messagebox
from tkcalendar import DateEntry
import json
from datetime import datetime

class ExpenseTrackerApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Expense Tracker")
        self.root.geometry("800x500")

        self.expenses = []
        self.load_data()

        # --- Виджеты ---
        # Поля ввода
        ttk.Label(root, text="Сумма:").grid(row=0, column=0, padx=10, pady=10)
        self.amount_entry = ttk.Entry(root)
        self.amount_entry.grid(row=0, column=1, padx=10, pady=10)

        ttk.Label(root, text="Категория:").grid(row=0, column=2, padx=10, pady=10)
        self.category_entry = ttk.Entry(root)
        self.category_entry.grid(row=0, column=3, padx=10, pady=10)

        ttk.Label(root, text="Дата:").grid(row=0, column=4, padx=10, pady=10)
        self.date_entry = DateEntry(root, date_pattern='yyyy-mm-dd')
        self.date_entry.grid(row=0, column=5, padx=10, pady=10)

        # Кнопка добавления
        ttk.Button(root, text="Добавить расход", command=self.add_expense).grid(row=0, column=6, padx=10, pady=10)

        # Таблица расходов
        self.tree = ttk.Treeview(root, columns=("amount", "category", "date"), show='headings')
        self.tree.heading("amount", text="Сумма")
        self.tree.heading("category", text="Категория")
        self.tree.heading("date", text="Дата")
        self.tree.grid(row=1, columnspan=7, sticky='nsew', padx=10, pady=10)

        # Фильтры
        ttk.Label(root, text="Фильтр по категории:").grid(row=2, column=2, padx=10, pady=5)
        self.filter_category = ttk.Combobox(root, values=self.get_unique_categories())
        self.filter_category.grid(row=2, column=3, padx=10, pady=5)
        ttk.Button(root, text="Фильтровать", command=self.filter_by_category).grid(row=2, column=4, padx=10, pady=5)

        ttk.Label(root, text="Период:").grid(row=2, column=0, padx=10, pady=5)
        self.start_date = DateEntry(root, date_pattern='yyyy-mm-dd')
        self.start_date.grid(row=2, column=1, padx=10, pady=5)
        self.end_date = DateEntry(root, date_pattern='yyyy-mm-dd')
        self.end_date.grid(row=2, column=5, padx=10, pady=5)
        ttk.Button(root, text="Сумма за период", command=self.sum_for_period).grid(row=2, column=6, padx=10, pady=5)

        # Сумма за период
        self.sum_label = ttk.Label(root, text="Сумма за период: 0")
        self.sum_label.grid(row=3, columnspan=7, pady=10)

    def add_expense(self):
        amount = self.amount_entry.get()
        category = self.category_entry.get()
        date = self.date_entry.get_date().strftime('%Y-%m-%d')

        if not amount.replace('.', '', 1).isdigit() or float(amount) <= 0:
            messagebox.showerror("Ошибка", "Сумма должна быть положительным числом!")
            return

        if not category:
            messagebox.showerror("Ошибка", "Введите категорию!")
            return

        expense = {
            "amount": float(amount),
            "category": category,
            "date": date
        }

        self.expenses.append(expense)
        self.save_data()

        self.update_table()

    def update_table(self):
        for i in self.tree.get_children():
            self.tree.delete(i)

        for exp in self.expenses:
            self.tree.insert("", tk.END, values=(exp["amount"], exp["category"], exp["date"]))

    def filter_by_category(self):
        cat = self.filter_category.get()
        filtered = [e for e in self.expenses if e["category"] == cat]

        for i in self.tree.get_children():
            self.tree.delete(i)

        for exp in filtered:
            self.tree.insert("", tk.END, values=(exp["amount"], exp["category"], exp["date"]))

    def sum_for_period(self):
        start = self.start_date.get_date().strftime('%Y-%m-%d')
        end = self.end_date.get_date().strftime('%Y-%m-%d')

        total = sum(
            e["amount"] for e in self.expenses
            if start <= e["date"] <= end
        )

        self.sum_label.config(text=f"Сумма за период: {total:.2f}")

    def get_unique_categories(self):
        return sorted({e["category"] for e in self.expenses})

    def save_data(self):
        with open("expenses.json", "w", encoding="utf-8") as f:
            json.dump(self.expenses, f, ensure_ascii=False, indent=4)

    def load_data(self):
        try:
            with open("expenses.json", "r", encoding="utf-8") as f:
                self.expenses = json.load(f)
                self.update_table()
                self.filter_category['values'] = self.get_unique_categories()
                self.filter_category.set('')
                self.sum_label.config(text="Сумма за период: 0")
                return True
        except FileNotFoundError:
            return False

if __name__ == "__main__":
    root = tk.Tk()
    app = ExpenseTrackerApp(root)
    root.mainloop()
3. Как это работает
Добавление расхода: Вводите сумму (только положительное число), категорию и дату. Нажимаете «Добавить расход» — запись появляется в таблице и сохраняется в expenses.json.
Фильтр по категории: Выбираете категорию из выпадающего списка и нажимаете «Фильтровать» — в таблице останутся только расходы по этой категории.
Сумма за период: Выбираете даты начала и конца периода — в нижней строке отобразится сумма расходов за этот интервал.
Сохранение/загрузка: Все данные хранятся в файле expenses.json. При запуске приложение автоматически загружает последние записи.
Валидация: Проверяется корректность суммы и категории.
4. (Опционально) Git
Если хотите использовать Git:

Инициализируйте репозиторий в папке проекта:
git init
git add .
git commit -m "Initial commit"
Можно добавить .gitignore для исключения временных файлов.
Для совместной работы или бэкапа — подключите удалённый репозиторий (например, на GitHub).
