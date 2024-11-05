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

         **Fuentes:[Funciones Normales Scala](https://www.diegocalvo.es/funcion-en-scala/)**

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

             (FILTER).- Selecciona los elementos de parámetros que cumplen con una condición específica asignada por nosotros. La función que le 
                        pasas a filter lo devuelve en un valor booleano (true o false), además solo los elementos para los que la función 
                        devuelve true se incluyen en el resultado: val numeros = List(1, 2, 3, 4)
                                                                   val pares = numeros.filter(x => x % 2 == 0)

             (REDUCE).- Entrelaza todos los elementos de una lista en un solo valor. La función reduce toma dos elementos de la lista y devuelve 
                        un solo valor, que luego se combina con los siguientes elementos hasta reducir la lista completa a un único valor, cabe 
                        recalcar que hay que señalar una excepción de error en caso de que nuestra lista solo cuente con un parámetro para que 
                        nuestro código no se altere: val numeros = List(1, 2, 3, 4)
                                                     val producto = numeros.reduce((a, b) => a * b)

    2.3) Comparación entre Ambas Funciones 

         -Syntaxis.-

                    (Función con nombre): *)Se define utilizando def, y recibe un nombre que se usa para llamarla
                                          *)Tiene una sintaxis más completa y clara, y puede ser reutilizada en varias partes del código

                    (Función sin nombre): *)Usualmente, se utiliza una expresión de función con el operador => (lambda)
                                          *)Es más concisa y se usa solo en contextos específicos, como argumentos de funciones de orden superior
                                            o en operaciones temporales
         -Legibilidad.-
                    (Función con nombre): *)Al darle un nombre el código es más fácil de entender, especialmente en funciones complejas o largas
                                          *)El código se vuelve autoexplicativo, ya que el nombre de la función indica su propósito

                    (Función sin nombre): *)Para funciones simples y cortas, puede hacer el código más conciso y fácil de leer
                                          *)El uso de una función sin nombre puede hacer que el código sea difícil de entender, ya que no hay un 
                                            nombre que describa su propósito

         -Reutilización.-
                    (Función con nombre): *)Se puede reutilizar en diferentes partes del código, lo que es útil cuando se necesita realizar la 
                                            misma operación en varios lugares
                                          

                    (Función sin nombre): *)No se puede reutilizar fácilmente ya que, al no tener nombre, suele ser específica a un contexto 
                                            determinado

            Fuentes:[Funciones Anónimas Scala](https://campusempresa.com/mod/scala/02-05-anonymous-functions)

 3) Código a Desarrollar

                                        def t(n: Int) = (1 to n).product


    3.1) Pasos a Realizar

         -Paso 1: Entender la función con nombre

           *Esta función toma un número entero n y devuelve el producto de todos los números desde 1 hasta n

         -Paso 2: Convertir la función a una versión sin nombre

           *Para hacer esto, necesitamos usar la sintaxis (parametros) => expresion, donde la expresión realiza el cálculo deseado, quedando de la                  
            siguiente forma: (n: Int) => (1 to n).product

 
 4) Conclusiones

    4.1) Recomendaciones Y Observaciones

    -A partir del desarrollo de esta consulta pude deducir que el lenguaje Scala implementando funciones con o sin nombre puede apoyar o afectar a 
     nuestro programa, quizás no de una forma funcional pero si en buenas practicas como la poca nitidez del código

    -Nuevas formas de poder realizar los códigos según diferentes tipos de lógica que lleguemos a ocupar, dependiendo de la problemática podemos 
     decidir que tipo de funciones nos convienen

    -La forma sorprendente de ver distintos puntos de la lógica en Scala que con la orientación de la primera clase nos indico que este era la 
     forma de aprender Scala, viendo distintas formas lógicas de desarrollar nuestros problemas


    4.2) Opinión personal

      `-No cerrarse a solo usar funciones de un tipo, dependiendo de nuestro tipo de proceso a desarrollar podemos alternar nuestras funciones `
       `sobre diferentes variables cómo pueden ser algunas comunes usando funciones con nombre, o en caso de tener alguna con una condición `
       `especial aplicar funciones sin nombre`

5) GRACIAS





        
 





































































































