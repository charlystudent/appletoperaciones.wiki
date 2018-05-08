## 4. ETAPA DE PRUEBAS

## 4.1. Plan de pruebas.

I.	Se realizarán sobre el ejecutable del programa.

II.	Las pruebas se realizarán a cada ítem que aparece en los listados del programa.

III.	Se realizarán por las 5 personas del equipo de trabajo.

## 4.2. Especificación de diseño de pruebas.

Un usuario puede ingresar, Jugar, cambiar nombre, volver a jugar para cambiar el resultado y eliminar el usuario.
Otro usuario diferente puede Jugar, cambiar nombre, volver a jugar para cambiar el resultado y eliminar el usuario.
Se puede ver el listado de los usuarios ordenándolos ascendente y descendentemente.
    
## 4.3. Especificación de casos de prueba.

Se deben responder las operaciones de forma correcta con los usuarios “Andrés” y “Beto”, incorrecto con “Carlos” y “Darío”, se debe cambiar el nombre de “Darío” por “Iván”, se debe eliminar a “Beto”, ordenar todos los usuarios ascendente y descendente, se debe buscar a “Carlos” y “Andrés”, debe volver a jugar respondiendo bien solo la unidad de la operación, se debe buscar a “Roberto” que no debe existir,  se debe modificar a “Manolo” que no debe existir y se debe eliminar a “Lucio” que no debe existir.

## 4.4. Especificación de procedimientos de prueba.

Paso 1: Crear el usuario
Paso 2: Jugar 
Paso 3: Repetir pasos 1 y 2 
Paso 4: Repetir pasos 1 y 2
Paso 5: Modificar nombre de un usuario
Paso 6: Ordenar los usuarios
Paso 7: Volver a jugar con un usuario
Paso 8: Eliminar un usuario 
Paso 9: Salir 

## 4.5. EJECUCIÓN DE LAS PRUEBAS.

# 4.5.1. Registro de pruebas.

**Prueba I**
Prueba realizada Por Iván Fresneda:
Entorno: Windows
Fecha de Ejecución: 05/05/2018
1.	Crear el usuario “Andrés”
2.	Se Juega la suma y se obtiene 9 puntos 
3.	Crear el usuario “Beto”
4.	Se Juega la suma y se obtiene 6 puntos 
5.	Crear el usuario “Carlos”
6.	Se Juega la suma y se obtiene 0 puntos 
7.	Se cambia el nombre de  “Carlos” por “Juan”
8.	Se ordenan descendente y ascendente, bien ambos casos.
9.	Se elimina a “Beto”
10.	 Nuevamente se ordenan descendente y ascendente, bien ambos casos.
11.	 Se busca a “Jessica” que no debe existir.
12.	 Se da “Salir” para finalizar el programa.
Resultado de Prueba: Error en la creación de usuario y salida de programa.

**Prueba II**
Prueba realizada Por Jairo Espinoza:
Entorno: Windows
Fecha de Ejecución: 05/05/2018
1.	 Crear el usuario “Sofía”
2.	 Se Juega la suma y se obtiene 6 puntos 
3.	 Crear el usuario “Camila”
4.	 Se Juega la resta y se obtiene 0 puntos 
5.	 Crear el usuario “Sebastian”
6.	 Se Juega la suma y se obtiene 9 puntos 
7.	 Se cambia el nombre de  “Sebastian” por “Felipe”
8.	 Se ordenan descendente y ascendente, bien ambos casos.
9.	 Se elimina a “Camila”
10.	 Nuevamente se ordenan descendente y ascendente, bien ambos casos.
11.	 Se vuelve a jugar con  “Santiago” pero no debe existir.
12.	 Se da “Salir” para finalizar el programa.
Resultado de Prueba: Error en el proceso de resta

**Prueba III**
Prueba realizada Por Dairo Fernández:
Entorno: Windows
Fecha de Ejecución: 05/05/2018
1.	Crear el usuario “Luis”
2.	Se Juega la suma y se obtiene 9 puntos 
3.	Crear el usuario “David”
4.	Se Juega la resta y se obtiene 6 puntos 
5.	Crear el usuario “Lida”
6.	Se Juega la suma y se obtiene 0 puntos 
7.	Se cambia el nombre de  “Luis” por “Mónica”
8.	Se ordenan descendente y ascendente, bien ambos casos.
9.	Se elimina a “Lida”
10.	Nuevamente se ordenan descendente y ascendente, bien ambos casos.
11.	Se crea nuevo usuario “David”, pero usuario ya existe.
12.	Se da “Salir” para finalizar el programa.
Resultado de Prueba: Correcto sin errores.

**Prueba IV**
Prueba realizada Por Vanner García:
Entorno: Windows
Fecha de Ejecución: 05/05/2018
1.	Crear el usuario “Jerónimo”
2.	Se Juega la suma y se obtiene 0 puntos 
3.	Crear el usuario “Natalia”
4.	Se Juega la resta y se obtiene 0 puntos 
5.	Crear el usuario “Pablo”
6.	Se Juega la suma y se obtiene 0 puntos 
7.	Se cambia el nombre de  “Pablo” por “Martín”
8.	Se ordenan descendente y ascendente, bien ambos casos.
9.	Se elimina a “Jerónimo”
10.	 Nuevamente se ordenan descendente y ascendente, bien ambos casos.
11.	 Se da “Salir” para finalizar el programa.
Resultado de Prueba: Correcto sin errores.

**Prueba V**
Prueba realizada Por Carlos Galvis:
Entorno: Windows
Fecha de Ejecución: 05/05/2018
1.	Crear el usuario “Dylan”
2.	Se Juega la suma y se obtiene 0 puntos 
3.	Crear el usuario “Julian”
4.	Se Juega la resta y se obtiene 0 puntos 
5.	Crear el usuario “Jenny”
6.	Se Juega la suma y se obtiene 0 puntos 
7.	Se cambia el nombre de  “Dylan” por “Emmanuel”
8.	Se ordenan descendente y ascendente, bien ambos casos.
9.	Se elimina a “Emmanuel”
10.	 Nuevamente se ordenan descendente y ascendente, bien ambos casos.
11.	 Se elimina a “Harold” pero usuario no existe.
12.	 Se da “Salir” para finalizar el programa.
Resultado de Prueba: Correcto sin errores.

## 4.6. INFORME DE INCIDENTES.

a.	Se encontró que al crear un nuevo usuario salían los dos mensajes de “Usuario no existe” y “Beto a Jugar”, se corrige sacando el mensaje “Usuario no existe” del ciclo donde no debería encontrarse.

b.	Al realizar una operación de resta correctamente y salió mensaje "ohh no!  fallaste, veamos en dónde ...", se encontró que la operación estaba sumando  y no restando.

c.	Al darle “Salir” volvía al menú, se encontró que no estaba bien asignada la variable para salir del ciclo. 

## 4.7. FINALIZACIÓN DE LAS PRUEBAS.

Al realizar las pruebas del ejecutable del programa se encontraron varias incidencias las cuales se describieron y corrigieron al instante, son errores básicos de lógica, fáciles de solucionar.

