

# PROGRAMA DE CONTROL DE INVENTARIO

# Matriz con los datos de los articulos
inventario = [
    ["A001", "Pantalla Samsung", 3, 10],
    ["A002", "Bateria iPhone", 12, 10],
    ["A003", "Cargador Tipo C", 5, 5],
    ["A004", "Vidrio templado", 2, 8],
    ["A005", "Cable USB", 15, 20]
]

# Funcion para calcular la cantidad a pedir
def calcular_reabastecimiento(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        return stock_minimo - stock_actual
    else:
        return 0

# Mostrar los resultados
print("===== CONTROL DE INVENTARIO =====")

for articulo in inventario:
    codigo = articulo[0]
    nombre = articulo[1]
    stock_actual = articulo[2]
    stock_minimo = articulo[3]

    cantidad_pedir = calcular_reabastecimiento(
        stock_actual, stock_minimo
    )

    print("\nCodigo:", codigo)
    print("Articulo:", nombre)
    print("Cantidad a solicitar:", cantidad_pedir)

print("\n===== FIN DEL PROGRAMA =====")
