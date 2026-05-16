# # Ejercicio 2:
# # Sistema de cobro seguro utilizando Decimal.
# #
# # El objetivo del programa es evitar errores
# # de precisión matemática al trabajar con dinero.
# #
# # El sistema:
# # - Solicita precios indefinidamente.
# # - Usa while para mantener el programa activo.
# # - Usa try-except para controlar errores.
# # - Utiliza Decimal para mayor precisión.
# # - Finaliza solamente cuando el usuario ingresa 0.


# Importación de Decimal desde el módulo decimal.
#
# Decimal permite trabajar con números decimales
# de manera exacta.
#
# Esto evita errores comunes de float.
#
# Ejemplo:
# 0.1 + 0.2 con float puede dar:
# 0.30000000000000004
#
# Con Decimal el resultado es exacto.
from decimal import Decimal


# Función principal del programa.
def main():

    # Variable acumuladora.
    #
    # Guarda el total acumulado de los productos.
    #
    # Se inicializa en Decimal("0")
    # para mantener precisión decimal.
    total = Decimal("0")

    # while True mantiene el programa funcionando
    # hasta que el usuario ingrese 0.
    while True:

        # try intenta ejecutar código
        # que podría producir errores.
        try:

            # input() solicita el precio del producto.
            precio = input("Ingrese el precio del producto ó (0 para salir): ")

            # Convierte el dato ingresado
            # a un número Decimal.
            precioDecimal = Decimal(precio)

            # Si el usuario ingresa 0,
            # el programa finaliza.
            if precioDecimal == 0:

                # break detiene el while.
                break

            # += suma el precio al total acumulado.
            #
            # Equivale a:
            # total = total + precioDecimal
            total += precioDecimal

            # f-string permite insertar variables
            # dentro de texto.
            #
            # Sintaxis:
            # f"texto {variable}"
            print(f"Total acumulado: ${total}")

        # ValueError ocurre cuando el usuario
        # escribe texto inválido en vez de números.
        #
        # Ejemplo:
        # hola
        # abc
        except ValueError:

            print("Error: debe ingresar un número válido.")

        # except captura cualquier otro error inesperado.
        except:

            print("Error: entrada inválida.")

    # Muestra el total final acumulado.
    print(f"\nTotal final acumulado: ${total}")


# main() ejecuta el programa completo.
main()