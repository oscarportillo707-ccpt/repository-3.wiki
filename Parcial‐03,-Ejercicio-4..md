# # Ejercicio 4:
# # Sistema de auditoría de registros.
# #
# # El programa simula una auditoría que revisa
# # registros desde el 1 hasta el 50.
# #
# # Reglas:
# # - Los múltiplos de 3 representan registros corruptos.
# # - Deben ignorarse utilizando continue.
# # - El número 42 representa una amenaza de seguridad.
# # - Cuando aparece 42, el programa debe detenerse usando break.
# # - Los demás registros deben procesarse normalmente.


# Esta función realiza la auditoría.
def auditarRegistros():

    # range(1, 51)
    #
    # Inicia en 1.
    # Finaliza antes de 51.
    #
    # Por lo tanto:
    # recorre desde 1 hasta 50.
    for numero in range(1, 51):

        # Verifica si el número actual es 42.
        #
        # El número 42 representa una amenaza
        # de seguridad crítica.
        if numero == 42:

            print("\nAlerta de seguridad detectada.")

            # break detiene completamente el bucle.
            #
            # El programa deja de procesar registros.
            break

        # El operador % es módulo.
        #
        # numero % 3 == 0 significa:
        # el número es múltiplo de 3.
        #
        # Los múltiplos de 3 representan
        # registros corruptos.
        if numero % 3 == 0:

            # continue salta la iteración actual.
            #
            # El registro no se imprime
            # y el programa continúa con el siguiente número.
            continue

        # f-string permite insertar variables
        # dentro de texto.
        #
        # Sintaxis:
        # f"texto {variable}"
        #
        # Aquí se muestra el ID del registro procesado.
        print(f"Procesando registro ID: {numero}")


# Función principal del programa.
def main():

    # Llamada a la función de auditoría.
    auditarRegistros()


# main() ejecuta todo el programa.
main()