# MATRIZ-PYTHON
Ejercicio fase 5 fundamentos de programación 
# Problema 3: Control de inventario y reabastecimiento
 
# Matriz: [Codigo, Nombre, Stock actual, Stock minimo]
inventario = [
    ["A001", "Teclado", 5, 10],
    ["A002", "Mouse", 15, 10],
    ["A003", "Monitor", 3, 8],
    ["A004", "Impresora", 4, 6],
    ["A005", "Audifonos", 12, 12]
]
 
 
# Funcion para calcular cuantas unidades se deben pedir
def calcular_reabastecimiento(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        cantidad_pedir = stock_minimo - stock_actual
    else:
        cantidad_pedir = 0
 
    return cantidad_pedir
 
 
# Funcion para revisar y mostrar el inventario
def mostrar_inventario():
    print("====== INFORME DE INVENTARIO ======")
 
    for articulo in inventario:
        codigo = articulo[0]
        nombre = articulo[1]
        stock_actual = articulo[2]
        stock_minimo = articulo[3]
 
        cantidad_pedir = calcular_reabastecimiento(
            stock_actual, stock_minimo
        )
 
        print("Codigo:", codigo)
        print("Articulo:", nombre)
        print("Cantidad a solicitar:", cantidad_pedir)
        print("-----------------------------------")
 
 
# Ejecutar el programa
mostrar_inventario()
