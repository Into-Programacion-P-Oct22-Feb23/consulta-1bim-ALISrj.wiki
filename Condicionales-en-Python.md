Para crear una sentencia condicional, se debe ubicar la palabra "If" y justo después esta, se escribe la condición lógica que gobierne el condicional, significa que mientras esta coondición sea verdadera, se va a entrar en el coondicional, y finalmente ":", para indicar que hasta ahí llega nuestra condición lógica, de esta forma:
numero = 1

**If numero == 1:**

En python no se utilizan llaves para definir el límite de una acción o un condicional en este caso, por lo que, es obligatorio trabajar con el indentado de código, que son tabulaciones a la línea, las cuales, hacen ver el código más limpio y las instrucciones dentro del condicional, como se muestra en el ejemplo, los guiones bajos, representarían el indentado:

**numero = 1**

**if numero == 1**

**____numero = 2**

Si se quiere salir o dejar de escribir instrucciones dentro del condicional, en la siguiente linea se trabaja sin el indentado así:

**numero = 1**

**if numero == 1**

**____numero = 2**

**print(numero)**

También tenemos los condicionales compuestos los cuales se escriben de la misma manera, pero añaden la palabra reservada "else", y luego los dos puntos(:), este no tiene coondición lógica pero si puede tener instrucciones, las cuáles se van a ejecutar, cuando la expressión lógica del if sea falsa: 

**numero = 1**

**if numero == 1:**

**____numero = 2**

**else:**

**____ numero = 3**

**print(numero)**

Bien, todos estos procesos nos ayudan a generar instrucciones mientras actúa solo una coondición lógica, pero podemos introducir varias coondiciones lógicas con la palabra reservada "elif" , la cual trabaja como el if normal, pero se la añade entre el if y el else, para indicar que existe otra expresión lógica a comparar, así:

**numero = 1**

**if numero == 1:**

**____numero = 2**

**elif numero == 2:**

**____numero = 3**

**else:**

**____ numero = 4**

**print(numero)**

Por último tenemos los coondicionales anidados, que no es más que meter una coondición dentro de otra:

**numero = 1**

**if numero <= 2:**

**____if numero == 1:**

**________numero = 2**

**____else:**

**________numero = 1**

**else:**

**____ numero = 3**

**print(numero)**