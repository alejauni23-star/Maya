# Maya
Parcial de lenguja de programación
import random
numero = random.randint(1000, 9999)
print("Número secreto generado (solo para pruebas):", numero)
#doble // es para que te de cifras enteras 
u = (numero // 1000) % 10
d = (numero // 100) % 10
c = (numero // 10) % 10
um = (numero // 1) % 10

intentos = 0
#ciclo condicional mientras, 
while intentos < 10:
    x = int(input("Ingrese un número de 4 dígitos: "))
    uu = (x // 1000) % 10
    dd = (x // 100) % 10
    cc = (x // 10) % 10
    umm = (x // 1) % 10

    fijas = 0
    if uu == u:
        fijas += 1
    if dd == d:
        fijas += 1
    if cc == c:
        fijas += 1
    if umm == um:
        fijas += 1

    picas = 0
    if uu == d or uu == c or uu == um:
        picas += 1
    if dd == u or dd == c or dd == um:
        picas += 1
    if cc == u or cc == d or cc == um:
        picas += 1
    if umm == u or umm == d or umm == c:
        picas += 1

    print("Fijas:", fijas, ", Picas:", picas)

    if fijas == 4:
        print("Adivinaste el número.")
        break

    intentos += 1

if intentos == 10:
    print("Perdiste. El número era:", numero)
