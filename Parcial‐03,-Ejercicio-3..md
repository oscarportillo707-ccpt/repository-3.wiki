# # Ejercicio 3:
# # Sistema de monitoreo de temperaturas industriales.
# #
# # El programa:
# # - Solicita 5 temperaturas enteras.
# # - Guarda las temperaturas en una lista.
# # - Usa try-except para validar errores.
# # - Usa for para recorrer la lista.
# # - Usa match-case para evaluar temperaturas.
# # - Usa operador ternario para clasificar estados.


# Esta función solicita las temperaturas al usuario.
def solicitarTemperaturas():

    # Lista vacía donde se almacenarán
    # las temperaturas ingresadas.
    temperaturas = []

    # while se ejecuta mientras la lista
    # tenga menos de 5 temperaturas.
    #
    # len(temperaturas)
    # cuenta cuántos elementos tiene la lista.
    while len(temperaturas) < 5:

        # try intenta ejecutar código
        # que podría generar errores.
        try:

            # input() solicita una temperatura.
            #
            # int() convierte el dato a número entero.
            #
            # len(temperaturas) + 1
            # se usa para mostrar el número actual
            # de temperatura solicitada.
            temperatura = int(
                input(f"Ingrese la temperatura {len(temperaturas) + 1}: ")
            )

            # append() agrega la temperatura
            # al final de la lista.
            temperaturas.append(temperatura)

        # ValueError ocurre cuando el usuario
        # escribe letras o símbolos
        # en lugar de números enteros.
        except ValueError:

            print("Error: ingrese un número entero válido.")

    # return devuelve la lista completa.
    return temperaturas


# Esta función analiza las temperaturas.
def evaluarTemperaturas(temperaturas):

    print("\n===== RESULTADOS =====")

    # for recorre cada temperatura
    # almacenada en la lista.
    for temperatura in temperaturas:

        print(f"\nTemperatura registrada: {temperatura}")

        # match-case evalúa diferentes casos
        # dependiendo del valor de la temperatura.
        match temperatura:

            # Este caso detecta temperaturas
            # menores o iguales a 0.
            #
            # if temperatura <= 0
            # funciona como condición adicional.
            case temperatura if temperatura <= 0:

                print("Alerta: Punto de Congelación")

            # Este caso detecta exactamente 100 grados.
            case 100:

                print("Alerta: Punto de Ebullición")

            # case _
            # representa el caso por defecto.
            #
            # Se ejecuta cuando la temperatura
            # no coincide con los casos anteriores.
            case _:

                # Operador ternario.
                #
                # Sintaxis:
                # valor_si_true if condicion else valor_si_false
                #
                # Si la temperatura está entre 10 y 30:
                # Estado: Estable
                #
                # Si está fuera de ese rango:
                # Estado: Crítico
                estado = (
                    "Estado: Estable" if 10 <= temperatura <= 30 else "Estado: Crítico"
                )

                print(estado)


# Función principal del programa.
def main():

    # Se almacenan las temperaturas ingresadas.
    temperaturas = solicitarTemperaturas()

    # Se evalúan las temperaturas registradas.
    evaluarTemperaturas(temperaturas)


# main() ejecuta todo el programa.
main()