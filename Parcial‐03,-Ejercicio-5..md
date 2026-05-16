# # Ejercicio 5:
# # Sistema de transformación de nombres.
# # El programa:
# # - Solicita el nombre completo del usuario.
# # - Valida que solo contenga letras.
# # - Convierte el nombre en una lista usando split().
# # - Invierte el orden usando slicing [::-1].
# # - Usa for anidado para recorrer palabras y letras.
# # - Imprime cada letra separada por puntos.


# Esta función solicita el nombre del usuario
# y valida que solamente contenga letras.
def solicitarNombre():

    # while True mantiene el ciclo activo
    # hasta que el usuario escriba un nombre válido.
    while True:

        # input() solicita el nombre completo.
        nombreCompleto = input("Ingrese su nombre completo: ")

        # replace(" ", "")
        
        # Elimina temporalmente los espacios.
        
        # Ejemplo:
        # "Oscar Portillo"
        #
        # Se convierte en:
        # "OscarPortillo"
        
        # isalpha()
        
        # Verifica que todos los caracteres
        # sean letras.
        
        # Si el usuario escribe números:
        # Oscar123
        
        # isalpha() devuelve False.
        if nombreCompleto.replace(" ", "").isalpha():

            # return devuelve el nombre válido
            # y finaliza el while.
            return nombreCompleto

        else:

            print("Error: ingrese un nombre válido.")


# Esta función transforma el nombre.
def transformarNombre():

    # Se obtiene el nombre validado.
    nombreCompleto = solicitarNombre()

    # split() divide el texto en una lista.
    
    # Ejemplo:
    # "Oscar Portillo"
    
    # Resultado:
    # ["Oscar", "Portillo"]
    partesNombre = nombreCompleto.split()

    # [::-1] es slicing con paso negativo.
    
    # Esto invierte el orden de la lista.
    
    # Resultado:
    # ["Portillo", "Oscar"]
    nombreInvertido = partesNombre[::-1]

    print("\n===== RESULTADO =====")

    # Primer for.
    
    # Recorre cada palabra de la lista invertida, para posteriormente procesarla.
    for palabra in nombreInvertido:

        # Variable acumuladora.
        
        # Se usará para construir la palabra
        # letra por letra.
        letrasSeparadas = ""

        # Segundo for anidado.
        
        # Recorre cada letra de la palabra actual.
        for letra in palabra:

            # += agrega contenido a la variable.
            
            # Se agrega cada letra seguida de un punto.
            
            # Ejemplo:
            # P.
            # P.o.
            # P.o.r.
            letrasSeparadas += letra + "."

        # [:-1] es slicing.
        
        # Elimina el último carácter.
        
        # En este caso elimina el último punto.
        print(letrasSeparadas[:-1])


# Función principal del programa.
def main():

    # Llamada a la función de transformación.
    transformarNombre()


# main() ejecuta todo el programa.
main()