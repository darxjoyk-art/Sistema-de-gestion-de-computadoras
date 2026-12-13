Lista de objetos en C++ — Control de Computadoras

Estudiante: Joisvel Darío Spencer Holguin

Matrícula: 2025-2791

Asignatura: Lógica de Programación

Caso de estudio: Laboratorio de informática — Centro Educativo Los Sabios

1. Descripción del caso

Anteriormente, el laboratorio de informática del Centro Educativo Los Sabios llevaba el control de sus equipos en un cuaderno físico, lo que dificultaba conocer en tiempo real qué computadoras estaban disponibles, ocupadas o dañadas.

Para resolver esta necesidad, se desarrolló una aplicación de consola en C++ que gestiona el inventario mediante programación orientada a objetos (clase Computadora) y almacenamiento dinámico utilizando std::vector<Computadora>.

2. Datos de entrada

Durante la ejecución y pruebas del sistema se ingresaron los siguientes datos por teclado:

Registro inicial de computadoras (mínimo 3 equipos):

Computadora 1: Código SAB-01 | Marca HP | Memoria RAM 8 GB

Computadora 2: Código SAB-02 | Marca DELL | Memoria RAM 16 GB

Computadora 3: Código SAB-03 | Marca LEVONO | Memoria RAM 12 GB

Opciones del menú ejecutadas en las pruebas:

Opción 2: Mostrar todas las computadoras registradas.

Opción 3: Seleccionar una computadora por código (SAB-02).

Opción 4: Asignar computadora.

Opción 6: Reportar daño.

Opción 7: Reparar computadora.

3. Proceso

Registro e inicialización: Al iniciar el programa, se solicita el registro de al menos tres computadoras. Se valida que el código no esté repetido, que los textos no queden vacíos y que la memoria RAM sea un número entero mayor que cero. Cada objeto se crea y se inserta en el vector<Computadora> mediante push_back().

Estado inicial: Por medio del constructor de la clase Computadora, cada equipo registrado inicia automáticamente con disponible = true y danada = false.

Gestión mediante menú interactivo: El usuario puede registrar nuevos equipos, listar el inventario completo, seleccionar un equipo específico por su código y ejecutar operaciones sobre él:

asignar(): Cambia disponible a false únicamente si el equipo está libre y no presenta daños.

liberar(): Cambia disponible a true si el equipo se encontraba ocupado.

reportarDano(): Marca el equipo como dañado (danada = true) e impide que vuelva a asignarse hasta ser reparado.

reparar(): Restaura un equipo dañado (danada = false) y lo deja nuevamente disponible (disponible = true).

mostrarInformacion(): Imprime en consola los atributos y el estado actual del equipo.

4. Salida

El sistema muestra mensajes claros de confirmación o advertencia ante cada operación, así como el listado formateado de las computadoras.

Captura 1: Registro y visualización inicial de computadoras

Muestra las tres computadoras registradas en el sistema con sus respectivos datos y su estado inicial (Disponible: Si y Danada: No).

Captura 2: Operaciones de asignación, daño y reparación

Muestra la ejecución de las operaciones de asignación, reporte de daño y reparación sobre la computadora SAB-02.