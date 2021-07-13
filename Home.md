# WIKI

Bienvenido a la wiki de ETSIDI search.

En este trabajo hemos desarrollado un programa que ayuda a los estudiantes de la ETSIDI a traves de cuatro opciones.En primer lugar nos pedirá el nombre del usuario, y a continuación se mostrara un menú con las opciones que puede llevar a cabo el programa:
0.  Salir: esta opción cierra el programa.
1.  Buscar un plan de estudios: al elegir esta opción obtenemos el plan de estudios de una carrera.
2.  Buscar asignaturas en funcion del curso:al elegir esta opción, solo se mostrará las asignaturas de un curso de una carrera.
3.  Buscar informacion sobre una asignatura:al elegir esta opción, obtenemos los datos mas relevantes de la asignatura buscada.
4.  Comparador de asignaturas:al elegir esta opción, compararemos las características de las asignaturas buscadas.

Al ejecutar el progama se pide al usuario que introducizca su nombre, y a continuación se nos muestra un menú con las opciones citadas anteriormente.
![](https://github.com/aigora/twIE_2021Ex-planesetsidi/blob/master/Images/1.png)
En el caso de escoger la opción 1, el usuario deberá escoger primeramente la carrera de la que quiere saber el plan de estudios.
![](https://github.com/aigora/twIE_2021Ex-planesetsidi/blob/master/Images/2.png)
En el siguiente ejemplo se escogió Ingeniería eléctrica y se muestra la tabla de su respectivo plan de estudios.
![](https://github.com/aigora/twIE_2021Ex-planesetsidi/blob/master/Images/3.png)
En el caso de escoger la opción 2, como en la opción 1,el usuario deberá escoger primeramente la carrera y a contuación el curso de la carrera y se le mostrarán en pantalla las asignaturas de ese curos específico.
![](https://github.com/aigora/twIE_2021Ex-planesetsidi/blob/master/Images/4.png)
En el caso de escoger la opción 3, se le pedirá al usuario que ingrese el nombre de una asignatura de la cual desea saber informacion.
![](https://github.com/aigora/twIE_2021Ex-planesetsidi/blob/master/Images/Captura%203.png)
En el caso de escoger la opcion 4, el usuario deberá ingresar el nombre de dos de las asignaturas que desea comparar.
![](https://github.com/aigora/twIE_2021Ex-planesetsidi/blob/master/Images/Captura%204.png)

Si escogemos la opción 0, se sale del programa.

En este programa se han utilizado las siguientes funciones:
1. *planesdeestudio*: esta funcion asigna un fichero para cada uno de los planes de estudio y se encarga de imprimir la tabla del plan de estudios de la carrera seleccionada por el usuario o de preguntar al usuario el curso del que desea saber las asignaturas de una determinada carrera e imprimir en pantalla la su correspondiente tabla. (Esta función realiza la opción 1 y 2 para evitar crear dos funciones que leean los siete ficheros de los planes de estudio)
2. las funciones *grados,cursos,cabecera,cabecera1,fintabla* y *fintabla1* son funciones auxiliares de *planesdeestudio* que muestran respectivamente los grados, los curso, la cabecera de la tabla del tabla del plan de estudios en la opcion 1, la cabecera de la tabla del tabla de las asignaturas por curso en la opción 2, el fin de la tabla de la opción 1 y el fin de la tabla de la opción 2.

En este programa utilizamos ocho ficheros. Estos son:
1. *PlanA.txt*:almacena el codigo, el nombre, el tipo, el número de créditos,el curso y el semestre de las asignaturas de Ingeniería Electónica Industrial y Automática
2. *PlanE.txt*:almacena el codigo, el nombre, el tipo, el número de créditos,el curso y el semestre de las asignaturas de Ingeniería Eléctrica
3. *PlanM.txt*:almacena el codigo, el nombre, el tipo, el número de créditos,el curso y el semestre de las asignaturas de Ingeniería Mecánica
4. *PlanQ.txt*:almacena el codigo, el nombre, el tipo, el número de créditos,el curso y el semestre de las asignaturas de Ingeniería Química
5. *PlanD.txt*:almacena el codigo, el nombre, el tipo, el número de créditos,el curso y el semestre de las asignaturas de Ingeniería en Diseño Industrial y Desarrollo de Producto
6. *PlanEE.txt*:almacena el codigo, el nombre, el tipo, el número de créditos,el curso y el semestre de las asignaturas del Doble grado en Ingeniería Elétrica y en Ingeniería Electrónica Industrial y Automática.
7. *PlanDM.txt*:almacena el codigo, el nombre, el tipo, el número de créditos,el curso y el semestre de las asignaturas del Doble grado en Ingeniería en Diseño Industrial y Desarrollo de Producto y en Ingenieria Mecanica.
8. *TodosPlanes.txt*:El fichero mas grande que almacena la información de todas las asignaturas.


