TRABAJO DE CONSULTA PROGRAMACION FUNCIONAL Y REACTIVA

Problemática: Implementación de Funciones sin nombre en método Scala y Compararlos con métodos con nombre 
 1) Funciones sin Nombre en Matemáticas

    1.1) Funciones anónimas 

         -En matemáticas se pueden usar expresiones sin necesidad de darles un nombre específico a las funciones. Esto es común en 
          temas como el cálculo(financiero, tributario, científico), en donde podemos trabajar con funciones anónimas o expresiones matemáticas 
          en lugar de definir una función nombrada

    1.2) Utilidad de Funciones anónimas

         -En cálculo integral o diferencial, a veces se habla directamente de la función o el operador, un claro ejemplo sería cuando estamos 
          formando la solución de un ejercicio matemático puede tener diferentes caminos a su resolución dependiendo de diferentes factores, 
          predecir el camino que usaría un usuario tomando en cuenta las posibilidades hace 
          complicada la ejecución no solamente en Scala sino en cualquier lenguaje de programación, por ende se usaría funciones sin nombre las  
          cuales facilitan el entendimiento y así con el nombre simple de la función se pueda invocar todos los metodos de dicha funcion para el 
          desarrollo de nuestro programa-problema

          _**Fuentes:[Funciones Anónimas ](https://es.mathworks.com/help/matlab/matlab_prog/anonymous-functions.html)**_

 2) Funciones con Nombre y Sin Nombre en Scala

    2.1) Funciones Con Nombre

         -Estas funciones en Scala son las más comunes, las cuales a base de hacer nuestro código de una forma mas lógica, ordenada y limpia, 
          generalmente estas se encargan de arrojar un resultado las cuales pasan por un proceso de recepción de parámetros, el calculo que 
          solicitamos y el tipo de valor que nos arrojara, por ejemplo: def sumar(a: Int, b: Int): Int = a + b
           *Donde usamos def para definir el nombre de nuestra función, en este caso sumar
           *Dentro de los paréntesis serían nuestros parámetros con su tipo de valor correspondiente
           *Terminamos definiendo cómo quiero que trabaje nuestra función, en este caso sumando la variable a + la variable b

         **[Funciones Normales Scala](https://www.diegocalvo.es/funcion-en-scala/)**

    2.2) Funciones Sin Nombre, Anónimas o Lambdas

         -En Scala, las funciones sin nombre o funciones anónimas (también llamadas lambdas) son útiles cuando necesitas definir una función que 
          se usarán temporalmente, sin necesidad de darle un nombre específico. Se suelen utilizar en métodos de orden superior, como map, 
          filter, o reduce, en los cuales pasas una función como argumento. Un ejemplo muy claro sería: (x: Int) => x * x
           *Donde a diferencia de las de función con nombre no usamos def
           *Se asigna el parámetro dentro de los paréntesis y el tipo de dato
           *Y la devolución de esta función sería el cuadrado del parámetro que reciba 

             (MAP).- Convierte cada elemento de una colección aplicando la función ordenada. La función que le pasas a map se aplica a cada 
                     elemento del parámetro o de una lista de parámetros, y el resultado es una nueva colección con el mismo número de elementos, 
                     pero transformados según la función aplicada: val numeros = List(1, 2, 3, 4)
                                                                   val cuadrados = numeros.map(x => x * x) 

             (FILTER).- 






        
 





































































































