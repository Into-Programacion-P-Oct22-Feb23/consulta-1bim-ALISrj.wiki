Para pedir datos por teclado en python se utiliza el comando input().
Un ejemplo podría ser: 

**print("Ingresa tu edad")**

**edad = input()**

Por defecto cuando escribimos un número, python lo guarda como cadena, por lo tanto no se podrían hacer operaciones, por esta razón en python debemos indicar al valor input que tipo de dato vamos a pedir(float,string,int), se hace de la siguiente forma: 

**print("Ingresa tu edad")**

**edad = int(input())**

Una característica de python, es que si queremos pedir un dato  sin dar salto de linea entre el dato guardado y el argumento que lo solicita, en la misma linea del input, podemos introducir el argumento y compactarlo más:

**edad = int(input("Ingresa tu edad"))**