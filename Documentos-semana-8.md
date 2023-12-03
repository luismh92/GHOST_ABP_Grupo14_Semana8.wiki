A continuación encontrará la carpeta que contiene el video de la estrategia de la semana 8, así como la documentación correspondiente a la estrategia de pruebas de 8 semanas y el inventario de pruebas exploratorias manuales que están listadas a continuación. Igualmente, encontrará las incidencias asociadas a las pruebas en la sección issues de este repositorio.

https://1drv.ms/f/s!AuwNpBW9kURksIsq5SyIICVtet-B8g?e=Yfb2Ri 


![image](https://github.com/luismh92/GHOST_ABP_Grupo14_Semana8/assets/142316799/61f17b98-16ab-4055-8d03-b0982f500c94)

# PRUEBAS EXPLORATORIAS

## Detalles de la Prueba

- **Aplicación bajo pruebas (APB):** Ghost APB
- **Versión/Hash commit:** Ghost -CLI version: 1.25.2 / Ghost version: 5.74.0
- **Ambiente de pruebas:** App web: Edge 117.0.2045.60; Intel(R) Core(TM) i5-13420H   2.10 GHz - RAM 40.0 GB - Windows 11 Home 22H2 1920x1080

## Escenarios de Pruebas Ejecutados

| Identificador | Fecha (dd/mm/aaaa) | Autor/Tester | Funcionalidad | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario | Enlace a video de la prueba | Errores encontrados (Id de las incidencias) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #001 | 2/12/2023 | Camilo Castro | Visitar sitio, registrarse como visitante del sitio | Funcional | Positivo | Validación de registro como visitante del sitio | [Video](https://1drv.ms/v/s!Ajb63RmdbsrmjxnRAsChmGHwh1E2?e=ecCtz6) | La app no envía email para confirmar registro |
| #002 | 2/12/2023 | Luis Mendoza | Settings, invitar personas como contributor | Funcional | Positivo | Validación de invitar personas con el role contributor | [Video](https://1drv.ms/v/s!Ajb63Rmdbsrmjxvc9chu_9-OEQFX?e=2yXtw1) | La app no envía email para invitar contributor |
| #003 | 2/12/2023 | Hernán Martínez | Settings, invitar personas como author | Funcional | Positivo | Validación de invitar personas con el role author | [Video](https://1drv.ms/v/s!Ajb63Rmdbsrmjxvc9chu_9-OEQFX?e=2yXtw1) | La app no envía email para invitar author |
| #004 | 2/12/2023 | Camilo Castro | Settings, invitar personas como editor | Funcional | Positivo | Validación de invitar personas con el role editor | [Video](https://1drv.ms/v/s!Ajb63Rmdbsrmjxvc9chu_9-OEQFX?e=2yXtw1) | La app no envía email para invitar editor |
| #005 | 2/12/2023 | Luis Mendoza | Settings, invitar personas como Admin | Funcional | Positivo | Validación de invitar personas con el role Administrator | [Video](https://1drv.ms/v/s!Ajb63RmdbsrmjyUVrKsWuxGg0t2D?e=x06aum) | La app no envía email para invitar admin |
| #006 | 2/12/2023 | Hernán Martínez | Cambiar correo de cuenta como member | Funcional | Positivo | Validación de cambio de correo de la cuenta con el role member | [Video](https://1drv.ms/v/s!Ajb63Rmdbsrmjx9VlHafjg9A_qzi?e=ecVmqe) | La app falla al hacer cambio de cuenta |
| #007 | 2/12/2023 | Camilo Castro | Iniciar sesión en el aplicativo Ghost como member | Funcional | Positivo | Validación de inicio de sesión en el aplicativo Ghost con el role member | [Video](https://1drv.ms/v/s!Ajb63Rmdbsrmjx3SvK3FJcWFKELy?e=aLbM4G) | La app falla al hacer login |
| #008 | 2/12/2023 | Luis Mendoza | Recuperar contraseña olvidada como admin | Funcional | Positivo | Validación de recuperar contraseña olvidada como admin | [Video](https://1drv.ms/v/s!Ajb63RmdbsrmjxIfrDzKcA4K4FV_?e=BuI3UB) | La app falla al intentar recuperar contraseña olvidada |
| #009 | 2/12/2023 | Hernán Martínez | Crear miembro (member dashboard) | Funcional | Positivo | Validación de creación de miembro desde el dashboard | [Video](https://1drv.ms/v/s!Ajb63RmdbsrmjxZKGhzmJ6cKB7gs?e=PstkL2) | La app falla al intentar crear un miembro desde el dashboard |
| #010 | 2/12/2023 | Camilo Castro | Reenviar invitación a personas con cualquier role | Funcional | Positivo | Validación de reenvío de invitación | [Video](https://1drv.ms/v/s!Ajb63RmdbsrmjyUVrKsWuxGg0t2D?e=HfaKMg) | La app falla al intentar reenviar invitación a persona |
| #011 | 2/12/2023 | Luis Mendoza | Crear miembro del sitio con nombre inválido superando el límite de caracteres | Funcional | Negativo | Validación de creación de miembro con nombre inválido superando el límite de caracteres | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIsyRT1GSVi2oj59LA?e=lMJ1tf) | La app falla al crear miembro del sitio con nombre inválido superando el límite de los caracteres |
| #012 | 2/12/2023 | Hernán Martínez | Crear miembro con email inválido superando el límite de caracteres permitido | Funcional | Negativo | Validación de creación de miembro con email inválido superando el límite de caracteres | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIsz-UFUROzFo4En-A?e=vUWWdB) | La app falla al crear un miembro con email inválido superando el límite de caracteres |
| #013 | 2/12/2023 | Camilo Castro | Crear miembro sin nombre | Funcional | Positivo | Validación de crear miembro sin nombre | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs0hdpY3OlpCWds8g?e=4sGTNd) | La app falla al permitir crear un miembro sin nombre |
| #014 | 2/12/2023 | Luis Mendoza | Crear post con formato de hora incorrecto en settings mas título | Funcional | Negativo | Validación de crear post con formato de hora incorrecto en settings mas título | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs12SfLOVQFEpiQQQ?e=K6FUkd) | La app falla al crear post con formato de hora incorrecto en settings mas título |
| #015 | 2/12/2023 | Hernán Martínez | Crear post con formato de hora incorrecto en settings mas contenido | Funcional | Negativo | Validación de crear post con formato de hora incorrecto en settings mas contenido | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs20qm7j-t0EPQEIQ?e=r4NorN) | La app falla al crear post con formato de hora incorrecto en settings mas contenido |
| #016 | 2/12/2023 | Camilo Castro | Crear post con formato de hora incorrecto en settings mas título y contenido | Funcional | Negativo | Validación de crear post con formato de hora incorrecto en settings mas título y contenido | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs36044swFKVWUevA?e=q2AvBE) | La app falla al crear post con formato de hora incorrecto mas título y contenido |
| #017 | 2/12/2023 | Luis Mendoza | Crear post con URL inválida, formato de hora incorrecto en settings y título | Funcional | Negativo | Validación de crear post con url inválida, formato de hora incorrecto en settings y título | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs57gynwd_cExYWrQ?e=xFazM0) | La app falla al crear post con URL inválida, formato de hora incorrecto en settings mas título |
| #018 | 2/12/2023 | Hernán Martínez | Crear post URL inválida, formato de hora incorrecto en settings mas contenido | Funcional | Negativo | Validación de crear post url inválida, formato de hora incorrecto en settings mas contenido | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs6gfOZ-z6cpaQ74w?e=xTrxex) | La app falla al crear post con URL inválida, formato de hora incorrecto en settings mas contenido |
| #019 | 2/12/2023 | Camilo Castro | Crear post URL inválida, formato de hora incorrecto en settings y título y contenido | Funcional | Negativo | Validación de crear post url inválida, formato de hora incorrecto en settings y título y contenido | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs4qS0hLP2UJw-yRQ?e=Z8VjmI) | La app falla al crear un post con URL inválida, formato de hora incorrecto mas título y contenido |
| #020 | 2/12/2023 | Luis Mendoza | Crear post superando el límite de caracteres para URL en settings | Funcional | Positivo | Validación de crear post superando el límite de caracteres para url en settings | [Video](https://1drv.ms/v/s!AuwNpBW9kURksIs7bZwYbvESe1WDsw?e=Lveq1U) | La app falla al crear un post superando el límite de caracteres para URL |
