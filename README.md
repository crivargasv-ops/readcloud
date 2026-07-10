# ==========================================================
# EVALUACIÓN FINAL TRANSVERSAL FPY1101
# Sistema de biblioteca digital ReadCloud
# ==========================================================


# -------------------- DICCIONARIOS INICIALES --------------------

libros = {
    "L001": [
        "Sombras del Sur",
        "A. Rojas",
        "novela",
        2019,
        "AndesPress",
        False
    ],
    "L002": [
        "Python en Ruta",
        "M. Diaz",
        "tecnología",
        2023,
        "CodeBooks",
        True
    ],
    "L003": [
        "Mar y Viento",
        "C. Silva",
        "poesía",
        2017,
        "Litoral",
        False
    ],
    "L004": [
        "Historia Breve",
        "J. Pérez",
        "historia",
        2015,
        "Cronos",
        False
    ],
    "L005": [
        "Mundos Lejanos",
        "L. Torres",
        "ciencia ficción",
        2021,
        "Orión",
        True
    ],
    "L006": [
        "Cocina Simple",
        "R. Soto",
        "cocina",
        2018,
        "Sabores",
        False
    ]
}


prestamos = {
    "L001": [500, 4],
    "L002": [700, 0],
    "L003": [300, 10],
    "L004": [400, 2],
    "L005": [600, 1],
    "L006": [350, 6]
}


# -------------------- MENÚ --------------------

def mostrar_menu():
    print("\n========== MENÚ PRINCIPAL ==========")
    print("1. Copias por género")
    print("2. Búsqueda de libros por rango de multa")
    print("3. Actualizar multa de libro")
    print("4. Agregar libro")
    print("5. Eliminar libro")
    print("6. Salir")
    print("====================================")


def leer_opcion_menu():
    while True:
        try:
            opcion = int(input("Ingrese opción: "))

            if 1 <= opcion <= 6:
                return opcion

            print("Debe seleccionar una opción válida")

        except ValueError:
            print("Debe seleccionar una opción válida")


# -------------------- FUNCIÓN DE BÚSQUEDA --------------------

def buscar_codigo(codigo, diccionario):
    codigo = codigo.strip().upper()

    if codigo in diccionario:
        return codigo

    return None


# -------------------- OPCIÓN 1 --------------------

def copias_genero(genero, libros, prestamos):
    total_copias = 0
    genero_buscado = genero.strip().lower()

    for codigo, datos_libro in libros.items():
        genero_libro = datos_libro[2].lower()

        if genero_libro == genero_buscado:
            total_copias += prestamos[codigo][1]

    print("El total de copias disponibles es:", total_copias)


# -------------------- OPCIÓN 2 --------------------

def busqueda_multa(
    multa_min,
    multa_max,
    libros,
    prestamos
):
    libros_encontrados = []

    for codigo, datos_prestamo in prestamos.items():
        precio_multa = datos_prestamo[0]
        copias_disponibles = datos_prestamo[1]

        cumple_rango = multa_min <= precio_multa <= multa_max
        tiene_copias = copias_disponibles > 0

        if cumple_rango and tiene_copias:
            titulo = libros[codigo][0]
            registro = f"{titulo}--{codigo}"
            libros_encontrados.append(registro)

    libros_encontrados.sort()

    if len(libros_encontrados) > 0:
        print(
            "Los libros encontrados son:",
            libros_encontrados
        )
    else:
        print("No hay libros en ese rango de multa.")


# -------------------- OPCIÓN 3 --------------------

def actualizar_multa(
    codigo,
    nueva_multa,
    prestamos
):
    codigo_encontrado = buscar_codigo(
        codigo,
        prestamos
    )

    if codigo_encontrado is None:
        return False

    prestamos[codigo_encontrado][0] = nueva_multa
    return True


# -------------------- VALIDACIONES OPCIÓN 4 --------------------

def validar_codigo(codigo):
    return codigo.strip() != ""


def validar_titulo(titulo):
    return titulo.strip() != ""


def validar_autor(autor):
    return autor.strip() != ""


def validar_genero(genero):
    return genero.strip() != ""


def validar_anio(anio):
    return anio > 0


def validar_editorial(editorial):
    return editorial.strip() != ""


def validar_novedad(novedad):
    return novedad.strip().lower() in ["s", "n"]


def validar_precio_multa(precio_multa):
    return precio_multa > 0


def validar_copias_disponibles(copias_disponibles):
    return copias_disponibles >= 0


def agregar_libro(
    codigo,
    titulo,
    autor,
    genero,
    anio,
    editorial,
    es_novedad,
    precio_multa,
    copias_disponibles,
    libros,
    prestamos
):
    codigo = codigo.strip().upper()

    if codigo in libros or codigo in prestamos:
        return False

    libros[codigo] = [
        titulo.strip(),
        autor.strip(),
        genero.strip(),
        anio,
        editorial.strip(),
        es_novedad
    ]

    prestamos[codigo] = [
        precio_multa,
        copias_disponibles
    ]

    return True


# -------------------- OPCIÓN 5 --------------------

def eliminar_libro(
    codigo,
    libros,
    prestamos
):
    codigo_encontrado = buscar_codigo(
        codigo,
        libros
    )

    if codigo_encontrado is None:
        return False

    del libros[codigo_encontrado]

    if codigo_encontrado in prestamos:
        del prestamos[codigo_encontrado]

    return True


# -------------------- PROGRAMA PRINCIPAL --------------------

while True:
    mostrar_menu()
    opcion = leer_opcion_menu()

    # OPCIÓN 1
    if opcion == 1:
        genero = input(
            "Ingrese género a consultar: "
        )

        copias_genero(
            genero,
            libros,
            prestamos
        )

    # OPCIÓN 2
    elif opcion == 2:
        while True:
            try:
                multa_min = int(
                    input("Ingrese multa mínima: ")
                )

                multa_max = int(
                    input("Ingrese multa máxima: ")
                )

                rango_valido = (
                    multa_min >= 0
                    and multa_max >= 0
                    and multa_min <= multa_max
                )

                if rango_valido:
                    break

                print("Debe ingresar un rango válido")

            except ValueError:
                print("Debe ingresar valores enteros")

        busqueda_multa(
            multa_min,
            multa_max,
            libros,
            prestamos
        )

    # OPCIÓN 3
    elif opcion == 3:
        repetir = "s"

        while repetir.lower() == "s":
            codigo = input(
                "Ingrese código del libro: "
            )

            while True:
                try:
                    nueva_multa = int(
                        input("Ingrese nueva multa: ")
                    )

                    if nueva_multa > 0:
                        break

                    print(
                        "La multa debe ser mayor que cero"
                    )

                except ValueError:
                    print(
                        "Debe ingresar un número entero"
                    )

            resultado = actualizar_multa(
                codigo,
                nueva_multa,
                prestamos
            )

            if resultado:
                print("Multa actualizada")
            else:
                print("El código no existe")

            while True:
                repetir = input(
                    "¿Desea actualizar otra multa "
                    "(s/n)?: "
                ).strip().lower()

                if repetir in ["s", "n"]:
                    break

                print("Debe ingresar s o n")

    # OPCIÓN 4
    elif opcion == 4:
        codigo = input(
            "Ingrese código del libro: "
        )

        titulo = input(
            "Ingrese título: "
        )

        autor = input(
            "Ingrese autor: "
        )

        genero = input(
            "Ingrese género: "
        )

        try:
            anio = int(
                input("Ingrese año de publicación: ")
            )

            editorial = input(
                "Ingrese editorial: "
            )

            novedad = input(
                "¿Es novedad? (s/n): "
            )

            precio_multa = int(
                input("Ingrese precio de multa: ")
            )

            copias_disponibles = int(
                input("Ingrese copias disponibles: ")
            )

            if not validar_codigo(codigo):
                print(
                    "El código no puede estar vacío"
                )

            elif codigo.strip().upper() in libros:
                print("El código ya existe")

            elif not validar_titulo(titulo):
                print(
                    "El título no puede estar vacío"
                )

            elif not validar_autor(autor):
                print(
                    "El autor no puede estar vacío"
                )

            elif not validar_genero(genero):
                print(
                    "El género no puede estar vacío"
                )

            elif not validar_anio(anio):
                print(
                    "El año debe ser mayor que cero"
                )

            elif not validar_editorial(editorial):
                print(
                    "La editorial no puede estar vacía"
                )

            elif not validar_novedad(novedad):
                print("Debe ingresar s o n")

            elif not validar_precio_multa(
                precio_multa
            ):
                print(
                    "La multa debe ser mayor que cero"
                )

            elif not validar_copias_disponibles(
                copias_disponibles
            ):
                print(
                    "Las copias disponibles "
                    "no pueden ser negativas"
                )

            else:
                es_novedad = (
                    novedad.strip().lower() == "s"
                )

                resultado = agregar_libro(
                    codigo,
                    titulo,
                    autor,
                    genero,
                    anio,
                    editorial,
                    es_novedad,
                    precio_multa,
                    copias_disponibles,
                    libros,
                    prestamos
                )

                if resultado:
                    print("Libro agregado")
                else:
                    print("El código ya existe")

        except ValueError:
            print("Debe ingresar valores enteros")

    # OPCIÓN 5
    elif opcion == 5:
        codigo = input(
            "Ingrese código del libro a eliminar: "
        )

        resultado = eliminar_libro(
            codigo,
            libros,
            prestamos
        )

        if resultado:
            print("Libro eliminado")
        else:
            print("El código no existe")

    # OPCIÓN 6
    elif opcion == 6:
        print("Programa finalizado.")
        break