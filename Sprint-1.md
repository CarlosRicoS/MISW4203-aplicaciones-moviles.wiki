# Sprint 1

## Semana 3
Registro reunión grupal:  
**Fecha y hora**: Abril 07 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 
- Realizamos ceremonia de retrospectiva y obtenemos el siguiente resultado.  
[Resultado retrospectiva](https://uniandes-my.sharepoint.com/:b:/g/personal/ha_ramirezg1_uniandes_edu_co/Efmovr8KCZFJin2VQrYPi-wBDMmXGKdB_8qlhU_cE-sfXg?e=J2Gf3g)  

- Adicionalmente generamos el siguiente sprint backlog por medio de la planeación del sprint 1.  
[Sprint 1 backlog](https://github.com/users/CarlosRicoS/projects/4/views/3)  

## Semana 4
Registro reunión grupal:  
**Fecha y hora**: Abril 21 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 

- Definimos las tareas a trabajar durante la 2da semana del sprint.
- Definimos la estrategia con la que continuaríamos trabajando las UI (archivos .XML).
- Definimos estrategias de arquitectura para la transferencia de datos desde las diferentes fuentes (API, SqLite o Caché) hacia la vista.
- De acuerdo con la sesión de dudas, quedó estipulado que solo se realizarán pruebas E2E y manuales.

## Arquitectura aplicación

[Arquitectura](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/Arquitectura-de-la-aplicaci%C3%B3n)

## Estrategia de pruebas - Sprint 1

### Objetivo

Validar que la aplicación implementa correctamente las historias de usuario definidas para el sprint 1, garantizando estabilidad en dispositivos Android (desde versión Lollipop ) mediante pruebas E2E manuales y automatizadas, con reporte de resultados y seguimiento de errores.

Las HU que se probaron son:

- [HU01 - Consultar catálogo de álbumes](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)
- [HU02 - Consultar la información detallada de un álbum](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

[Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/c_ricos_uniandes_edu_co/EZL-u6dao0pDplDpfvEj9wEBaJdy7REKtFHlX3xT_GVCOw?e=6QjaSV)

## Resultado pruebas Sprint 1

Para la `HU01` se ejecutan dos sets de pruebas automatizadas E2E exitosas y para la `HU02` se ejecutan 3 sets de pruebas exitosas.
Se realizaron pruebas manuales para toda la aplicación y se logran evidenciar los siguientes Bugs.

### Bugs encontrados

- [No se muestra un spinner de carga al acceder a los detalles de un álbum](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/62)
- [La opción de búsqueda permanece visible incluso cuando no se está mostrando un listado de álbumes](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/63)
- [El ícono de hamburguesa se muestra en pantallas donde debería aparecer una flecha de retorno](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/64)

### Evidencias Pruebas automatizadas E2E

- [HU01](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![Screenshot from 2025-04-27 10-11-09](https://github.com/user-attachments/assets/60457a29-7607-4c7b-8110-03f40568bd5b)

- [HU02](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![Screenshot from 2025-04-27 10-12-11](https://github.com/user-attachments/assets/47f81861-499d-49ff-ba93-a9df8b5f6755)

### Evidencias Pruebas manuales

- [HU01](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![HU01](https://github.com/user-attachments/assets/e5c4db53-f682-4a5e-b2ab-bf67154cc551)

- [HU02](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![HU02](https://github.com/user-attachments/assets/e85b0557-7cc3-42d6-8d9c-7c689ef82113)
