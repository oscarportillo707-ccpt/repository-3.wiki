# # Ejercicio 1:
# # Sistema de clasificación de paquetes de envío.
# #
# # El programa trabaja con etiquetas con formato:
# # AÑO-CATEGORIA-PAIS
# #
# # Ejemplo:
# # 2024-TECNOLOGIA-SV
#
# Funciones del programa:
# - Solicitar una etiqueta.
# - Validar la entrada.
# - Extraer la categoría usando slicing.
# - Clasificar la ruta usando operador ternario.
# - Mantener un menú utilizando while.


# Esta función extrae la categoría de la etiqueta.
# Se usa split("-") para dividir el texto en partes.
#
# Ejemplo:
# "2024-TECNOLOGIA-SV"
#
# Resultado:
# ["2024", "TECNOLOGIA", "SV"]
#
# Luego se obtiene la posición [1],
# que corresponde a la categoría.
#
# [:] representa slicing y significa:
# tomar todos los caracteres.
def extraerCategoria(etiqueta):

    partes = etiqueta.split("-")

    categoria = partes[1][:]

    return categoria


# Esta función clasifica la ruta del paquete.
#
# Se utiliza un operador ternario.
#
# Sintaxis:
# valor_si_true if condicion else valor_si_false
#
# endswith("SV")
# verifica si la etiqueta termina en SV.
#
# Si termina en SV:
# Ruta Local
#
# Si no:
# Ruta Internacional
def clasificarRuta(etiqueta):

    ruta = "Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional"

    return ruta


# Función principal del programa.
#
# Controla el menú y el flujo general.
def main():

    # while True mantiene el programa funcionando
    # hasta que ocurra un break.
    while True:

        print("\n===== SISTEMA DE ENVÍOS =====")
        print("1. Ingresar etiqueta")
        print("2. Salir")

        # input() permite al usuario escribir una opción.
        opcion = input("Seleccione una opción: ")

        # Si el usuario selecciona 1,
        # se solicita la etiqueta.
        if opcion == "1":

            etiqueta = input("Ingrese la etiqueta de rastreo: ")

            # Validación de seguridad.
            #
            # "" representa una cadena vacía.
            # None representa un valor nulo.
            #
            # Si ocurre alguna de las dos,
            # el programa muestra error y finaliza.
            if etiqueta == "" or etiqueta is None:

                print("Error: La etiqueta está vacía. Fin")

                # break finaliza el while.
                break

            # split("-") divide la etiqueta
            # en diferentes partes.
            partes = etiqueta.split("-")

            # len(partes) cuenta cuántos elementos
            # tiene la lista.
            #
            # El formato correcto debe tener:
            # [AÑO, CATEGORIA, PAIS]
            #
            # Es decir:
            # exactamente 3 partes.
            if len(partes) != 3:

                print("Error: formato inválido.")

                break

            # Llamada a la función que extrae la categoría.
            categoria = extraerCategoria(etiqueta)

            print("\nCategoría:", categoria)

            # Llamada a la función que clasifica la ruta.
            resultadoRuta = clasificarRuta(etiqueta)

            print(resultadoRuta)

        # Si el usuario selecciona 2,
        # el programa finaliza.
        elif opcion == "2":

            print("Finalizando el programa")

            break

        # Si la opción no existe,
        # se muestra un mensaje de error.
        else:
            print("Opción inválida.")


# main() ejecuta todo el programa.
main()