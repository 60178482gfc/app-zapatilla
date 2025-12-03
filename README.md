import tkinter as tk
from tkinter import messagebox
import sqlite3

# Crear la base de datos
conn = sqlite3.connect("tienda_zapatillas.db")
cursor = conn.cursor()
cursor.execute('''
CREATE TABLE IF NOT EXISTS zapatillas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nombre TEXT,
    talla TEXT,
    precio REAL,
    stock INTEGER
)
''')
conn.commit()

# Función para agregar zapatilla
def agregar_zapatilla():
    talla = entry_talla.get()
    try:
        precio = float(entry_precio.get())
        stock = int(entry_stock.get())
    except ValueError:
        messagebox.showerror("Error", "Precio y Stock deben ser números")
        return

    cursor.execute("INSERT INTO zapatillas (nombre, talla, precio, stock) VALUES (?, ?, ?, ?)",
                   (talla, precio, stock))
    conn.commit()
    messagebox.showinfo("Éxito", "Zapatilla agregada")
    listar_zapatillas()

# Función para listar zapatillas
def listar_zapatillas():
    listbox_zapatillas.delete(0, tk.END)
    cursor.execute("SELECT * FROM zapatillas")
    for zapatilla in cursor.fetchall():
        display_text = f"{zapatilla[0]} - {zapatilla[1]} ({zapatilla[2]}) ${zapatilla[3]} Stock: {zapatilla[4]}"
        listbox_zapatillas.insert(tk.END, display_text)
        # Cambiar color según stock
        if zapatilla[4] == 0:
            listbox_zapatillas.itemconfig(tk.END, {'fg':'red'})
        elif zapatilla[4] < 5:
            listbox_zapatillas.itemconfig(tk.END, {'fg':'orange'})
        else:
            listbox_zapatillas.itemconfig(tk.END, {'fg':'green'})

# Función para borrar zapatilla seleccionada
def borrar_zapatilla():
    seleccion = listbox_zapatillas.curselection()
    if not seleccion:
        messagebox.showwarning("Atención", "Selecciona una zapatilla para borrar")
        return
    item = listbox_zapatillas.get(seleccion)
    zapatilla_id = item.split(" - ")[0]  # Obtener ID de la zapatilla
    cursor.execute("DELETE FROM zapatillas WHERE id = ?", (zapatilla_id,))
    conn.commit()
    messagebox.showinfo("Éxito", "Zapatilla borrada")
    listar_zapatillas()

# Interfaz
root = tk.Tk()
root.title("Tienda de Zapatillas")
root.configure(bg="#f0f8ff")  # Fondo azul claro

# Labels
tk.Label(root, text="Talla", bg="#f0f8ff", fg="#00008b").grid(row=1, column=0, pady=5)
tk.Label(root, text="Precio", bg="#f0f8ff", fg="#00008b").grid(row=2, column=0, pady=5)
tk.Label(root, text="Stock", bg="#f0f8ff", fg="#00008b").grid(row=3, column=0, pady=5)

# Entradas
entry_talla = tk.Entry(root)
entry_talla.grid(row=1, column=1, pady=5)
entry_precio = tk.Entry(root)
entry_precio.grid(row=2, column=1, pady=5)
entry_stock = tk.Entry(root)
entry_stock.grid(row=3, column=1, pady=5)

# Botones
tk.Button(root, text="Agregar zapatilla", command=agregar_zapatilla, bg="#4caf50", fg="white").grid(row=4, column=0, pady=10)
tk.Button(root, text="Borrar zapatilla", command=borrar_zapatilla, bg="#f44336", fg="white").grid(row=4, column=1, pady=10)

# Listbox
listbox_zapatillas = tk.Listbox(root, width=50, bg="#e6f7ff")
listbox_zapatillas.grid(row=5, column=0, columnspan=2, pady=10)

listar_zapatillas()
root.mainloop()


