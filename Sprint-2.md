# Sprint 2

## Semana 5
Registro reunión grupal:  
**Fecha y hora**: Abril 28 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 
- Realizamos ceremonia de retrospectiva y obtenemos el siguiente resultado.  
[Resultado retrospectiva sprint 2](https://uniandes-my.sharepoint.com/:b:/g/personal/ha_ramirezg1_uniandes_edu_co/Eeq-QG0t20ZPmkhQEETZLUYBG1iNRYBHBpiHEGhp2sG3gQ?e=ryU34Z)  

- Adicionalmente generamos el siguiente sprint backlog por medio de la planeación del sprint 1.  
[Sprint 2 backlog](https://github.com/users/CarlosRicoS/projects/4/views/3?filterQuery=iteration%3A%22Sprint+2%22)  

## Semana 6
Registro reunión grupal:  
**Fecha y hora**: Mayo 05 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 
- Realizamos revisión de las tareas pendientes de implementación.
- Definimos estrategia para implementar optimización de la aplicación y cómo vamos a realizar el registro en la wiki.
- Distribuimos tareas para completar la entrega de este sprint.

## Gráfica velocidad sprint 1

![Velocidad sprint 1](https://github.com/user-attachments/assets/2e5afe81-56f7-4b61-83f8-82e7c7da602f)

**Reflexión**: A pesar de que terminamos varias tareas durante la primer semana del sprint, nos hizo falta actualizar el board, en parte porque estabamos esperando a completar algunas pruebas automatizadas. Sin embargo, tenemos como compromiso para este sprint, mejorar el manejo del tablero para obtener una medición más precisa de la velocidad del equipo.

## Optimizaciones

| Nombre | Solucionado por | Pull Request |
| --- | --- | --- |
| Micro-optimización: Eliminar imports redundantes | Angel Henao | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/79)  |
| Micro-optimización: Unnecesary parent layout | Hernan Jimenez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/82)  |
| Micro-optimización: KSP instead of Kapt | Hector Ramirez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/84)  |
| Micro-optimización: Implementar cache para imagenes con Glidle | Hector Ramirez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/85)  |
| Micro-optimización: Weak references on adapters data | Hernan Jimenez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/89)  |
| Micro-optimización: Unused resources | Carlos Rico | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/83)  |
| Micro-optimización: Overdrawing  | Hector Ramirez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/81)  |
| Micro-optimización: Invalidating All Recycler view data | Hernan Jimenez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/80)  |
| Micro-optimización: Eliminar imports innecesarios | Angel Henao | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/80)  |
| Micro-optimización: Implementar cache with Sqlite y Room | Carlos Rico | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/78)  |

## Arquitectura aplicación

[Arquitectura Sprint 2](Arquitectura-de-la-aplicación#sprint-2)

## Estrategia de pruebas - Sprint 2

### Objetivo
Validar que la aplicación implementa correctamente las historias de usuario definidas para el sprint 2, garantizando estabilidad y mejor desempeño en dispositivos Android (desde versión Lollipop ) mediante pruebas E2E manuales y automatizadas, con reporte de resultados y seguimiento de errores.

Las HU que se probaron son:

- [HU03 - Consultar el listado de artistas](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03)
- [HU04 - Consultar la información detallada de un artista](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04)
- [HU05 - Consultar listado de coleccionistas](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05)

[Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/ha_ramirezg1_uniandes_edu_co/EcemOU4l1tNEt9o9MQpQgwoBK5FoTWFXvBp7ffXh52KqAg?e=m4TvW6)

### Perfilamiento de Desempeño

Para llevar a cabo el perfilamiento de desempeño, utilizamos los siguientes dispositivos físicos:

- Xiaomi POCO F2 Pro  
- Samsung S20 FE  
- Vivo Y16


**Memoria RAM**

Para comparar el uso de memoria RAM entre la versión 1.0 y la versión 2.0 de la aplicación, ejecutamos una serie de pasos idénticos en ambas versiones. Las acciones realizadas fueron las siguientes:

1. Iniciar la aplicación y esperar la carga completa del listado de álbumes.  
2. Realizar scroll hasta el final de la lista y volver a la parte superior.  
3. Abrir los detalles del primer álbum y navegar por sus tres pestañas.  
4. Regresar al listado de álbumes.  
5. Repetir los pasos 3 y 4 para dos álbumes adicionales.

Los resultados obtenidos fueron:

- Reducción en el consumo de memoria RAM en la versión optimizada.  
- Menor cantidad de objetos asignados en memoria en la versión 2.0.  
- Mayor fluidez en la interfaz gráfica y tiempos de carga reducidos gracias al uso de caché.

A continuación, se presentan capturas de pantalla que muestran el uso de memoria durante los pasos descritos anteriormente, para cada uno de los dispositivos utilizados:

- Xiaomi POCO F2 Pro - Versión 1.0  
  ![Memory V1 0 - Poco F2](https://github.com/user-attachments/assets/d1f5ab42-168f-4fe3-8301-78937debc227)

- Xiaomi POCO F2 Pro - Versión 2.0  
  ![Memory V2 0 - Poco F2](https://github.com/user-attachments/assets/16c3e2ae-59c8-4f38-8db7-2dd0ce97c8a1)

- Samsung S20 - Versión 1.0  
  ![s20_v1](https://github.com/user-attachments/assets/a5b00c79-aa32-45c4-9020-32b73b8f11a7)

- Samsung S20 - Versión 2.0  
  ![s20_v2](https://github.com/user-attachments/assets/9670d81e-518b-4dc3-b95c-7bd46f8e3f91)

- Vivo Y16 - Versión 1.0  
  ![vivo_v1](https://github.com/user-attachments/assets/4313d4ff-0633-4894-83b2-8936892c5cf8)

- Vivo Y16 - Versión 2.0  
  ![vivo_v2](https://github.com/user-attachments/assets/d1e19551-6d17-4b06-a166-5a0b411cfde6)


**Peticiones de Red**

Para el perfilamiento del uso de red, utilizamos un Xiaomi POCO F2 Pro. Las pruebas realizadas pueden verse [aquí](https://www.youtube.com/watch?v=A1p20xmgz-c).


### Evidencias Pruebas automatizadas E2E
- DetailedPerformerTest [HU04](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04) <img width="1234" alt="image" src="https://github.com/user-attachments/assets/e7ad972f-3a50-4d6d-89dc-101ff6eab6a5" />
- DetailedAlbumTest [HU02](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02) <img width="1236" alt="image" src="https://github.com/user-attachments/assets/df154d3d-e875-4246-b82f-77e452d00891" />
- ListAlbumTest [HU01](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01) <img width="1242" alt="image" src="https://github.com/user-attachments/assets/a84c7a9b-4b2b-4ae2-9931-8a3d22b11c08" />
- ListCollectorTest [HU05](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05) <img width="1242" alt="image" src="https://github.com/user-attachments/assets/8d8d28fd-64de-4f11-a55f-cfbfaf9ba531" />
- ListPerformerTest [HU03](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03) <img width="1237" alt="image" src="https://github.com/user-attachments/assets/b60c9e7d-cbef-4cb3-aba1-ac0d6423b4cf" />

### Evidencias Pruebas manuales
- [HU01](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![HU01](https://github.com/user-attachments/assets/e5c4db53-f682-4a5e-b2ab-bf67154cc551)

- [HU02](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![HU02](https://github.com/user-attachments/assets/e85b0557-7cc3-42d6-8d9c-7c689ef82113)

- [HU03](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03)

![list artists](https://github.com/user-attachments/assets/a89b7f51-f1f3-4d07-a46c-297ababd6e87)

- [HU04](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04)

![artist details](https://github.com/user-attachments/assets/8cd01d59-b525-4a6c-a204-3a66d07457af)

- [HU05](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05)

![HU05](https://github.com/user-attachments/assets/9caff52c-3a9f-4928-947f-4bef30e218a4)