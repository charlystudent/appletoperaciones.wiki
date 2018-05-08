
PROYECTO SOWFTWARE MATEMATICO






APPLET PARA AYUDA DE SUMAS Y RESTAS PARA NIÑOS





		IVAN DARIO FRESNEDA RAMIREZ 		1711025025
		JAIRO ALFONSO ESPINOSA RIAÑO 		1312120102
		DAIRO FERNANDEZ DIAZ 			1711021830
		CARLOS JULIO GALVIS CESPEDES 		1310013841
		VANNER ALEXANDER GARCIA ESTRADA 	1711025550







ENTREGADO A
NELSON ORLANDO PEREZ ECHEVERRI









ESTRUCTURA DE DATOS
DEPARTAMENTO DE CIENCIAS BÁSICAS
FACULTAD DE INGENIERÍA Y CIENCIAS BÁSICAS
POLITÉCNICO GRANCOLOMBIANO
1. ETAPA DE IMPLEMENTACIÓN


Fue un reto muy bonito realizar este programa, nos exigió tiempo y análisis para realizar investigaciones de procedimientos desconocidos, donde las lecturas constantes y videos revisados, nos aconsejaban procesos que debíamos aplicar, para encontrar la mejor funcionalidad del programa y cumplir las exigencias del tutor.

Fue un aprendizaje constante, de geniales ideas y errores tontos, logrando cada objetivo aplicando las ideas iniciales, moldeando la sintaxis para completar las tareas y realizando pruebas varias veces para verificar el proceso, y eliminar los errores presentados.

Ya al final con la felicidad del ver el programa en ejecución, la alegría de sentir que nuestro tiempo y esfuerzo fue aplicado correctamente, y ante todo por el excelente conocimiento adquirido, nos sentimos orgullosos de nuestro trabajo y sabiendo que  a medida de crezcamos como lo hemos hecho, las oportunidades e ideas para un futuro programa pueden bridar soluciones a nuestro entorno.    


2. CASOS DE USO

Identificador: CU-001
Nombre: Modificar nombre de usuario del listado.
Descripción: Luego de terminadas las oportunidades de cada usuario y armada la tabla de Ranking se ofrece al usuario si desea modificar el nombre de usuario que ingreso al inicio.
Actores: Los participantes en el Juego.
Entradas: Nombres de los participantes, respuestas de los ejercicios.
Salidas: Listado de usuarios y sus puntajes.
Precondiciones: La variable nombre no debe estar vacía.
Post-condiciones: La variable nombre y puntaje no deben estar vacíos.
Casos de excepción: Si la variable nombre esta vacía debe indicar “Registre un nombre”.  

Identificador: CU-002
Nombre: Eliminar usuario en el Ranking.
Descripción: Luego de terminadas las oportunidades de cada usuario y armada la tabla de Ranking se ofrece al usuario si desea eliminar el usuario que ingreso al inicio.
Actores: Los participantes en el Juego.
Entradas: Nombres del participante.
Salidas: Listado de usuarios y sus puntajes.
Precondiciones: La variable nombre no debe estar vacía.
Post-condiciones: La variable nombre y puntaje no deben estar vacíos.
Casos de excepción: Si la variable nombre esta vacía debe indicar “Registre un nombre”.  

Identificador: CU-003
Nombre: Ordenar Ranking  por usuario.
Descripción: Luego de terminadas las oportunidades de cada usuario y armado el listado se ofrece al usuario si desea ordenar por “nombre” de forma ascendente o descendente.
Actores: Los participantes en el Juego.
Entradas: Ninguno.
Salidas: Listado de usuarios y sus puntajes.
Precondiciones: La variable nombre no debe estar vacía.
Post-condiciones: La variable nombre y puntaje no deben estar vacios.
Casos de excepción: Si la variable nombre esta vacia debe indiar “Registre un nombre”.  

Identificador: CU-004
Nombre: Buscar usuario en el Ranking.
Descripción: Luego de terminadas las oportunidades de cada usuario y armado el listado se ofrece al usuario si desea buscar por “nombre” 1 usuario.
Actores: Los partcipantes en el Juego.
Entradas: Nombre del participante.
Salidas: Listado de usuarios y sus puntajes.
Precondiciones: La variable nombre no debe estar vacia.
Post-condiciones: La variable nombre y puntaje no deben estar vacios.
Casos de excepción: Si la variable nombre esta vacia debe indiar “Registre un nombre”.  

Identificador: CU-005
Nombre: Agregar nuevo usuario en el Ranking.
Descripción: Se ofrecela alternativa de agregar un nuevo usuario al juego.
Actores: Nuevo partcipante del Juego.
Entradas: Nombre del participante.
Salidas: Listado de usuarios y sus puntajes.
Precondiciones: La variable nombre no debe estar vacia.
Post-condiciones: La variable nombre y puntaje no deben estar vacios.
Casos de excepción: Si la variable nombre esta vacia debe indiar “Registre un nombre”.  




Identificador: CU-006
Nombre: Usuario vuelve a jugar para cambiar puntuación.
Descripción: Se ofrece la alternativa de que el usuario vuelva a jugar y cambiar su puntuación.
Actores: Partcipante del Juego.
Entradas: Nombre del participante.
Salidas: Listado de usuarios y sus puntajes.
Precondiciones: La variable nombre no debe estar vacia.
Post-condiciones: La variable nombre y puntaje no deben estar vacios.
Casos de excepción: Si la variable nombre esta vacia debe indiar “Registre un nombre”.  


3. PSEUDOCÓDIGO:

Algoritmo : Modificar nombre de usuario -  CU-001
Entradas
Entero:  val5, opcion, calct, Numeroaleatorio1, Numeroaleatorio1, puntaje1, puntaje2, puntaje3, puntaje4
Cadena: nombreusuario , operacion
Pre: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”
Inicio
Leer opcion 
If  (opcion==1)
Leer nombreusuario
Leer operación
If 
operacion=”suma”
   calct = Numeroaleatorio1 + Numeroaleatorio2
   Leer val5 
else 
   calct = Numeroaleatorio1 - Numeroaleatorio2
   Leer val5 
end if
   if(val5== calct)
      puntaje[j]=9
   else
   //Se inician comparciones
      valaunidad = val5 % 10;
      vala7 = val5 / 10;
      valacentena = vala7 / 10;
      valadecena = vala7 % 10;
      valbunidad = calct % 10;
      valb7 = calct / 10;
      valbcentena = calct / 10;
      valbdecena = calct % 10;
      if(valaunidad == valbunidad)
         puntaje1=3
      else
         puntaje1=0
      end if

      if(valadecena == valbdecena)
         puntaje2=3
      else
         puntaje2=0
      end if
      if(valacentena == valbcentena)
         puntaje3=3
      else
         puntaje3=0
      end if
     puntaje4=puntaje1+ puntaje2+ puntaje3
    Lista.setnombre = nuevonombre
    Lista.setpuntaje= puntaje4
end if
Fin
Salidas: Lista
Pos: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”


Algoritmo : Modificar nombre de usuario -  CU-002
Entradas
Entero:  opcion, 
Cadena: nombreusuario , nuevonombre, operación, opcion
Pre: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”
Inicio
Leer opcion 
If  (opcion==2)
    Leer nombreusuario
    Lista.remove = nombreusuario
End if
Fin
Salidas: Lista
Pos: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”







Algoritmo : Ordenar Ranking  por usuario -  CU-003
Entradas
Entero:  Opcion2
Cadena: opcion
Pre: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”
Inicio
Leer opcion 
If  (opcion==3)
   Leer Opcion2
   If lista.equal(“Ascendente”) 
   Collections.sort (Listado)  
   Else 
    Collections.reverse (Listado)  
   End if
End if
Fin
Salidas: Lista
Pos: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”

Algoritmo : Buscar usuario en el Ranking -  CU-004
Entradas
Entero:  opcion
Cadena: nombreusuario 
Pre: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”
Inicio
Leer opcion 
If  (opcion==4)
   Leer nombreusuario
   Listado.getNombre= nombreusuario 
Imprimir listado (nombreusuario,puntaje )
End if
Fin
Salidas: Lista
Pos: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”

Algoritmo : Agregar nuevo usuario en el Ranking -  CU-005
Entradas
Entero:  val5, opcion, calct, Numeroaleatorio1, Numeroaleatorio1, puntaje1, puntaje2, puntaje3, puntaje4
Cadena: nombreusuario , operación
Pre: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”
Inicio
Leer opcion 
If  (opcion==5)
Leer nombreusuario
Leer operación
If 
operación=”suma”
   calct = Numeroaleatorio1 + Numeroaleatorio2
   Leer val5 
else 
   calct = Numeroaleatorio1 - Numeroaleatorio2
   Leer val5 
end if
   if(val5== calct)
      puntaje[j]=9
   else
   //Se inician comparciones
      valaunidad = val5 % 10;
      vala7 = val5 / 10;
      valacentena = vala7 / 10;
      valadecena = vala7 % 10;
      valbunidad = calct % 10;
      valb7 = calct / 10;
      valbcentena = calct / 10;
      valbdecena = calct % 10;
      if(valaunidad == valbunidad)
         puntaje1=3
      else
         puntaje1=0
      end if

      if(valadecena == valbdecena)
         puntaje2=3
      else
         puntaje2=0
      end if
      if(valacentena == valbcentena)
         puntaje3=3
      else
         puntaje3=0
      end if
     puntaje4=puntaje1+ puntaje2+ puntaje3
    Lista.setnombre = nuevonombre
    Lista.setpuntaje= puntaje4
end if
Fin
Salidas: Lista
Pos: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”



Algoritmo : Usuario vuelve a jugar para cambiar puntuación -  CU-006
Entradas
Entero:  val5, opcion, calct, Numeroaleatorio1, Numeroaleatorio1, puntaje1, puntaje2, puntaje3, puntaje4
Cadena: nombreusuario , operacion
Pre: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”
Inicio
Leer opcion 
If  (opcion==5)
Leer nombreusuario
If listado.getnombre(nombreusuario)
Leer operación
If 
operación=”suma”
   calct = Numeroaleatorio1 + Numeroaleatorio2
   Leer val5 
else 
   calct = Numeroaleatorio1 - Numeroaleatorio2
   Leer val5 
end if
   if(val5== calct)
      puntaje[j]=9
   else
   //Se inician comparciones
      valaunidad = val5 % 10;
      vala7 = val5 / 10;
      valacentena = vala7 / 10;
      valadecena = vala7 % 10;
      valbunidad = calct % 10;
      valb7 = calct / 10;
      valbcentena = calct / 10;
      valbdecena = calct % 10;
      if(valaunidad == valbunidad)
         puntaje1=3
      else
         puntaje1=0
      end if

      if(valadecena == valbdecena)
         puntaje2=3
      else
         puntaje2=0
      end if
      if(valacentena == valbcentena)
         puntaje3=3
      else
         puntaje3=0
      end if
     puntaje4=puntaje1+ puntaje2+ puntaje3
    Lista.setnombre = nuevonombre
    Lista.setpuntaje= puntaje4
  end if
end if
Fin
Salidas: Lista
Pos: Cantidad de Usuarios > 0 y Nombre Usuarios <> “”

