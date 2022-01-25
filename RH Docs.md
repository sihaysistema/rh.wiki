# RH Docs

> Referencia: https://ipip.ori.org/newAB5CKey.htm para crear la aplicación

Aplicación complemento de modulo **Recursos Humanos** para hacer la prueba psimetrica BIG5 y hacer comparaciones de los resultados con los perfiles de personalidad que necesite.

- [RH Docs](#rh-docs)
  * [Acceso al modulo](#acceso-al-modulo)
  * [Sección Parámetros](#secci-n-par-metros)
    + [Doctype `Modelos de Big5`](#doctype--modelos-de-big5-)
      - [Descripción](#descripci-n)
      - [Permisos](#permisos)
    + [Doctype `Perfil de personalidad`](#doctype--perfil-de-personalidad-)
      - [Descripción](#descripci-n-1)
      - [Permisos](#permisos-1)
      - [¿Como crear un perfil de personalidad para aplicante?](#-como-crear-un-perfil-de-personalidad-para-aplicante-)
  * [Sección Tests](#secci-n-tests)
    + [Page `Big 5 Test`](#page--big-5-test-)
      - [Descripción](#descripci-n-2)
      - [Permisos](#permisos-2)
      - [¿Como hacer la prueba BIG5?](#-como-hacer-la-prueba-big5-)
      - [Resultados de prueba](#resultados-de-prueba)
  * [Sección Resultados](#secci-n-resultados)
    + [Doctype `Resultados de BIG5`](#doctype--resultados-de-big5-)
      - [Descripción](#descripci-n-3)
      - [Permisos](#permisos-3)
      - [¿Como entender los resultados?](#-como-entender-los-resultados-)

## Acceso al modulo

En la parte izquierda encontraras el acceso al modulo.

![rh-1](/../assets/img/rh-1.png)

**Consta de 3 secciones.**

- Parámetros
- Tests
- Resultados

## Sección Parámetros

### Doctype `Modelos de Big5`

#### Descripción

En este doctype se encuentran 100 preguntas con sus parámetros que se utilizan para generar el test de BIG5.

> NOTA: Eliminar o agregar preguntas puede alterar los resultados

#### Permisos

El usuario con los perfiles de rol **Administrador** y **RH-L3** tiene los permisos de:

<img src="/../assets/img/rhrol-1.png" alt="rhrol-1" style="zoom:75%;" />

**RH-L2**

Solo puede seleccionar y leer

**RH-L1** 

> Asignar este permisos a los usuarios que van aplicar al test

Solo puede leer

### Doctype `Perfil de personalidad`

#### Descripción

Su finalidad es crear perfiles de personalidad para X puesto de desee. Los resultados que genere X aplicante se comparan con estos perfiles. (Mas detalles en doctype de resultados)

#### Permisos

Los usuarios con perfil de rol **Administrador** y **RH-L3** tiene los permisos de:

<img src="/../assets/img/rhrol-2.png" alt="rhrol-2" style="zoom:75%;" />

**RH-L2**

Solo tiene permiso de lectura

**RH-L1**

No tiene acceso a este doctype

#### ¿Como crear un perfil de personalidad para aplicante?

Si tiene los permisos correctos podrá acceder al doctype, al entrar encontrara un botón `Agregar Perfil De Personalidad` al presionarlo se creara un nuevo registro listo para que ingrese datos. Encontrara los siguientes campos:

`Puesto`: Seleccione el puesto que busca que apliquen los usuarios.

`Sección parametros de big5` en esta sección encontrara campos para mínimos y máximos con las distintas categorías que tiene el BIG 5, **Extraversión, Aceptabilidad, Concienciación, Apertura** llene los campos como mas le convenga. Ejemplo:

![rh-2](/../assets/img/rh-2.png)

Al terminar de llenar los datos solo presione el botón **Guardar**

## Sección Tests

### Page `Big 5 Test`

#### Descripción

Es una pagina donde se genera el cuestionario de BI5 con las preguntas ordenadas aleatoriamente.

#### Permisos

Los usuarios con los siguientes roles podrán acceder al cuestionario.

![rhrol-3](/../assets/img/rhrol-3.png)

#### ¿Como hacer la prueba BIG5?

> La prueba demo se genero seleccionado respuestas random

Acceda a la pagina desde el modulo RH como se muestra en la imagen.

![rh-3](/../assets/img/rh-3.png)

Al entrar encontrara lo siguiente:

![rh-4](/../assets/img/rh-4.png)

Complete cada pregunta marcando una de las 5 opciones.

Al finalizar el cuestionario presione el botón **COMPLETAR** la barra en la parte superior debe estar al 100% es decir responder todas las preguntas sinceramente.

![rh-5](/../assets/img/rh-5.png)

#### Resultados de prueba

Tras completar el resultado se mostraran sus resultados, estos se guardaran automáticamente y se comparan con los posibles perfiles a los que pueda aplicar. Tome una captura de pantalla si desea guardar la grafica con los resultados.

> Los resultados los debe revisar el jefe de recursos humanos o similar para terminar de filtrar los perfiles.

![rh-6](/../assets/img/rh-6.png)

## Sección Resultados

### Doctype `Resultados de BIG5`

#### Descripción

En el se guardan todos los resultados de las pruebas que se generen.

![rh-7](/../assets/img/rh-7.png)

#### Permisos

El usuario con rol de permisos **Administrator** y **RH-L3** puede:

![rhrol-4](/../assets/img/rhrol-4.png)

El usuario con el rol de permisos **RH-L2** solo puede leer y seleccionar. El rol de permisos **RH-L1** no tiene acceso a este doctype.

#### ¿Como entender los resultados?

![rh-8](/../assets/img/rh-8.png)

En la parte superior encontrara quien, fecha hora y desde donde se completo la prueba.

En la sección **Resultados** encontrara la puntuación por cada área.

En la sección **Perfiles recomendados**  encontrara uno, varios o ningún perfil que aplique al puesto que usted esta buscando. Ejemplo: El usuario Administrador aplica para el puesto Investigador según los perfiles de personalidad que usted haya creado. Puede verlo en la imagen.

**Desde la lista de resultados** puede usar los filtros para obtener datos fácilmente. Ejemplo: Obteniendo a los usuarios que aplican para el puesto de Investigador.

![rh-9](/../assets/img/rh-9.png)
