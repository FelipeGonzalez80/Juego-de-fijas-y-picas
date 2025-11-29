start = True
continuar = True
while start:
  a= (int(input("ingrese 1er valor secreto")))
  b = (int(input("ingrese 2do valor secreto")))
  c= (int(input("ingrese 3er valor secreto")))
  d= (int(input("ingrese 4to valor secreto")))
  seleccion = [a, b, c, d]
  Continuar = True
  for numero in seleccion:
    if numero <1 or numero>9:
      print("Números fuera del rango")
      continuar = False
      break
  if continuar:
    if a == b or a == c or a == d or b == c or b == d or c == d:
      print("Números repetidos")
      continuar = False
  if continuar:
    print("El número secreto ha sido establecido")
  if continuar:
    input("Presione enter para adivinar el número")
    start = False
start = True
while start:
  p=0
  j=0
  e= (int(input("ingrese 1er valor")))
  f= (int(input("ingrese 2do valor")))
  g= (int(input("ingrese 3er valor")))
  h= (int(input("ingrese 4to valor")))
  seleccion_b = [e, f, g, h]
  continuar= True
  for numero in seleccion_b:
    if numero <1 or numero>9:
      print("Números fuera del rango")
      continuar = False
      break
  if continuar: 
    if e == f or e == g or e == h or f == g or f == h or g == h:
      print("Números repetidos")
      continuar = False
  if continuar:
    if a == e:#a
      j=j+1
      #print("!", seleccion_b, "presenta +1 pica¡")
    if b == f:#b
      j=j+1
     # print("!", seleccion_b, "presenta +1 pica¡")
    if c == g:#c
      j=j+1
      #print("!", seleccion_b, "presenta +1 pica¡")
 
    if d == h:#d
      j=j+1
   #   print("!", seleccion_b, "presenta +1 pica¡")
    if seleccion[1] == e or  seleccion[2] == e or  seleccion[3] == e: #picas
      p=p+1
    if seleccion[0] == f or  seleccion[2] == f or  seleccion[3] == f: #picas
      p=p+1
    if seleccion[0] == g or  seleccion[1] == g or  seleccion[3] == g: #picas
      p=p+1
    if seleccion[0] == h or  seleccion[1] == h or  seleccion[2] == h: #picas
      p=p+1
    print ("Su número elegido", seleccion_b, "Presenta un total de fijas:", j, "y picas: ", p )
  if j == 4:
    print("!Ha completado todas las picas¡, el valor del número secreto es: ", seleccion)
    break
