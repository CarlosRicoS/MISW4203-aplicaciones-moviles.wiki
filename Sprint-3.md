# Sprint 3

## Semana 7

**Fecha y hora**: Mayo 12 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 

- Realizamos ceremonia de retrospectiva y obtenemos el siguiente resultado.  
[Resultado retrospectiva sprint 2](https://uniandes-my.sharepoint.com/:b:/g/personal/ha_ramirezg1_uniandes_edu_co/EQ5DrUOYqihPudFrWj7Ny0oBPKErOmQMtajsX9DSsPIKTw?e=nrEgtN)

- Adicionalmente generamos el siguiente sprint backlog por medio de la planeación del sprint 3.  
[Sprint 3 backlog](https://github.com/users/CarlosRicoS/projects/4/views/3?filterQuery=iteration%3A%22Sprint+3%22)  

## Semana 8

Registro reunión grupal:  
**Fecha y hora**: Mayo 19 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 
- Revisamos estado del board del proyecto.
- Realizamos definición de las tareas pendientes para el entregable del sprint 3.
- Distribuimos tareas faltantes entre los integrantes del equipo.
- Establecimos fecha dentro de la semana para consolidar la entrega.

## Gráfica velocidad sprint 2

![Velocidad sprint 2](https://github.com/user-attachments/assets/1ee37a1c-1521-4b2d-8a1e-c78f663a8270)

**Reflexión**: 
- El equipo tuvo una buena velocidad iniciando el sprint y hacia el 8 de mayo ya se podía ver espacio para abordar la carga de las tareas de micro-optimizaciones, por eso se agregaron las nuevas tareas y se ve el aumento de capacidad.

- Podemos observar un mejor manejo de los tiempos, de manera que la ejecución de las tareas se distribuyó más adecuadamente en el tiempo. Así se puede evidenciar mejoría con respecto al primer sprint.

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

La tabla anterior muestra todas las optimizaciones realizadas en la aplicación con el objetivo de mejorar el rendimiento, reducir el consumo de memoria RAM y prevenir la aparición de ANRs.

Durante la tercera iteración, uno de los compromisos establecidos en la retrospectiva fue ejecutar de manera continua el análisis de código estático y corregir todos los posibles problemas detectados antes de integrar los cambios al repositorio. De esta forma, evitamos reintroducir errores que ya habían sido previamente solucionados.

A continuación, se presenta una captura de pantalla con los resultados obtenidos mediante LINT, donde se puede observar que no se han identificado nuevos problemas de rendimiento ni de accesibilidad. Los únicos dos issues reportados corresponden a los ya listados anteriormente, y en los issues asociados se explica la razón por la cual no han podido ser resueltos.

![image](https://github.com/user-attachments/assets/b87a6eb4-714f-45ec-a8d1-a2bad3592de7)


## Arquitectura aplicación

[Arquitectura Sprint 3](Arquitectura-de-la-aplicación#sprint-3)

## Estrategia de pruebas - Sprint 3

### Objetivo
Validar que la aplicación implementa correctamente las historias de usuario definidas para el sprint 3, garantizando estabilidad y mejor desempeño en dispositivos Android (desde versión Lollipop ) mediante pruebas E2E manuales y automatizadas, con reporte de resultados y seguimiento de errores.

Las HU que se probaron son:

- [HU06 - Consultar la información detallada de coleccionista](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)
- [HU07 - Crear un álbum](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)
- [HU09 - Comentar un álbum](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)

[Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/r/personal/c_ricos_uniandes_edu_co/Documents/Aplicaiones%20m%C3%B3viles/Estrategia%20Pruebas%20Sprint%203.docx?d=w7d03ea43be48483787c9f0cf88ef31e0&csf=1&web=1&e=WX5k4g)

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
- ListAlbumTest [HU01](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01) <img width="1242" alt="image" src="https://github.com/user-attachments/assets/a84c7a9b-4b2b-4ae2-9931-8a3d22b11c08" />
- DetailedAlbumTest [HU02](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02) <img width="1236" alt="image" src="https://github.com/user-attachments/assets/df154d3d-e875-4246-b82f-77e452d00891" />
- ListPerformerTest [HU03](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03) <img width="1237" alt="image" src="https://github.com/user-attachments/assets/b60c9e7d-cbef-4cb3-aba1-ac0d6423b4cf" />
- DetailedPerformerTest [HU04](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04) <img width="1234" alt="image" src="https://github.com/user-attachments/assets/e7ad972f-3a50-4d6d-89dc-101ff6eab6a5" />
- ListCollectorTest [HU05](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05) <img width="1242" alt="image" src="https://github.com/user-attachments/assets/8d8d28fd-64de-4f11-a55f-cfbfaf9ba531" />
- CollectorDetailTest [HU06](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06) <img width="1231" alt="image" src="https://github.com/user-attachments/assets/f39d2518-6bae-4e09-b454-5a7043acbd58" />
- NewAlbumTest [HU07](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07) <img width="1238" alt="image" src="https://github.com/user-attachments/assets/8d38d5e9-318d-4e1a-a1fa-f2bcc0fe54e7" />
- DetailedAlbumTest::addCommentTest [HU09](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09) <img width="1238" alt="image" src="https://github.com/user-attachments/assets/3327954a-1ed7-45cb-afad-370f838e9ed2" />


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

- [HU06](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)

![HU06](https://github.com/user-attachments/assets/957e8711-3005-4d76-916b-88ddf81f37bf)

- [HU07](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)

![HU07](https://github.com/user-attachments/assets/1161b0c5-c453-42a4-9bae-294022e8fb6f)

- [HU09](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)

![HU09](https://github.com/user-attachments/assets/95607c5e-f54f-46d5-a454-74c8bf9a80a1)


### Pruebas de accesibilidad

- [HU01 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![HU01 - Claro](https://github.com/user-attachments/assets/408fc5cc-18f4-491d-9829-ddafea813147)

- [HU01 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![HU01 - Oscuro](https://github.com/user-attachments/assets/54c65987-4b9c-4a40-8799-f1b3a8326827)

- [HU02 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![HU02 - Claro](https://github.com/user-attachments/assets/2c009573-a4e0-4f18-b22d-6382655792ea)

- [HU02 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![HU02 - Oscuro](https://github.com/user-attachments/assets/3f0454d9-b5b8-4f1f-bfe2-ef7a57aa1ecb)

- [HU03 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03)

![HU03 - Claro](https://github.com/user-attachments/assets/8b873bcc-25a6-4c7d-9214-3c9767e56609)

- [HU03 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03)

![HU03 - Oscuro](https://github.com/user-attachments/assets/129fad14-63aa-4f3d-aa67-8090a723e9ab)

- [HU04 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04)

![HU04 - Claro](https://github.com/user-attachments/assets/fbb17db2-8d11-4029-ba85-bff4ae514698)

- [HU04 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04)

![HU04 - Oscuro](https://github.com/user-attachments/assets/b2b3c51b-2642-4359-982d-1141e3bc6c73)

- [HU05 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05)

![HU05 - Claro](https://github.com/user-attachments/assets/6e80c7ed-1bf6-4460-a25f-859d35a81c13)

- [HU05 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05)

![HU05 - Oscuro](https://github.com/user-attachments/assets/6ad17606-9bb9-488b-b7b0-6df940913b6b)

- [HU06 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)

![HU06 - Claro](https://github.com/user-attachments/assets/1ae33b8a-7355-4e02-a90d-a0e603f4be4b)

- [HU06 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)

![HU06 - Oscuro](https://github.com/user-attachments/assets/1f97e717-bc58-4561-8e47-dfbf4f4faae9)

- [HU07 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)

![HU07-Claro](https://github.com/user-attachments/assets/411786f8-2bb2-4003-8a43-f32bbb86f834)

- [HU07 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)

![HU07-Oscuro](https://github.com/user-attachments/assets/25584df0-d253-4b58-a5fc-390e2567e31a)

- [HU09 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)

![HU09-Claro](https://github.com/user-attachments/assets/06b6fdd4-511d-4ca1-b5db-0117b8a8c0d8)

- [HU09 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)

![HU09-Oscuro](https://github.com/user-attachments/assets/739fb33b-d5f0-4bd2-a855-fa26180b0a79)

Durante la ejecución de las pruebas de accesibilidad, se identificaron varios errores, principalmente al cambiar entre los temas claro y oscuro. La mayoría de estos problemas fueron solucionados durante el sprint; sin embargo, como se muestra en las evidencias, hubo dos que no pudieron resolverse y que aún permanecen en el backlog del proyecto. Para más detalles sobre los errores detectados, por favor consulte el listado al final de este documento.

### Pruebas aleatorias tipo Monkey.

Se realiza ejecución de las pruebas aleatorias de reconocimiento utilizando la herramienta Monkey con el **SEED  123456789** por medio del siguiente comando:

```shell
# Start screen recording and store its PID
adb shell screenrecord /sdcard/monkey_test.mp4 &

# Run Monkey
adb shell monkey -p co.edu.uniandes.miso.vinilos --pct-syskeys 0 --pct-motion 0 --pct-anyevent 0 --pct-flip 0 --pct-pinchzoom 0 --pct-rotation 1 --throttle 200 -s 123456789 -v 100000 > monkey_stdout.log 2> monkey_stderr.log;

# Stop screen recording gracefully by sending SIGINT (signal 2) to all screenrecord processes
adb shell pkill -2 screenrecord

# Wait a short while to allow screenrecord to finalize the MP4 file
sleep 2

# Pull the recorded video from the device
adb pull /sdcard/monkey_test.mp4
```

Se obtienen como resultados los siguientes logs:
  - [Monkey logs](https://uniandes-my.sharepoint.com/:u:/g/personal/c_ricos_uniandes_edu_co/ERkAmEyWjE1Em13mYO59qpIBOzVAdSfwLL0RwqhCssjujA?e=gJtnru)
  - [Monkey error logs](https://uniandes-my.sharepoint.com/:u:/g/personal/c_ricos_uniandes_edu_co/EaTRyrzf9z9EhFNZS9c36QwBFbsPfwJf658vv939kn_1ww?e=JrNVsP)
  - [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/c_ricos_uniandes_edu_co/Ebg4oIkobfBBktKCcmWGuNsBADA0kRUg14XYgX9wh8S5Vw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vbLcNk)

### Pruebas de exploración sistemática con TestLab Robo - Firebase

Con el proposito de realizar una cobertura de la segmentación, teninedo en cuenta diferentes versiones de API, tamaños de pantalla y fabricantes, se realizan pruebas de exploración sistemática en los siguientes dispositivos:

![image](https://github.com/user-attachments/assets/3424fa4a-016a-4c62-9368-c492840ab71d)

1. **Small Phone, 4.65in/12cm (Arm), virtual, nivel de API 35**
  - **Problemas de la prueba**
    ![image](https://github.com/user-attachments/assets/354781e2-42f5-44fc-ba5e-47b4e4114468)
  - **Accesibilidad**
    ![image](https://github.com/user-attachments/assets/1f960a8a-e0bd-4cf6-a109-232fb8fe575e)
  - [Evidencias](https://uniandes-my.sharepoint.com/:f:/g/personal/c_ricos_uniandes_edu_co/EnOpm57VF-JBn9s3wcahxc0B8msOi6B-DG7IXaP1FuBZWw?e=SszIna)

2. **Medium Tablet, 10.05in/25cm (Arm), virtual, nivel de API 35**
  - **Problemas de la prueba**
    ![image](https://github.com/user-attachments/assets/52206067-b784-4483-919a-b6d6551ede24)

  - **Accesibilidad**
    ![image](https://github.com/user-attachments/assets/9b76fce1-83c0-422d-b048-324a1ab6b1c3)
  - [Evidencias](https://uniandes-my.sharepoint.com/:f:/g/personal/c_ricos_uniandes_edu_co/EtZ17kmyMbdCsQn2tyENwu4BNe_5j-FhCk_bTdt9-rd68Q?e=ef7yaN)

3. **Pixel 5, nivel de API 30**
  - **Problemas de la prueba**
    ![image](https://github.com/user-attachments/assets/d82a5627-5629-43c3-bbef-fb7271e0ab41)
  - **Accesibilidad**
    ![image](https://github.com/user-attachments/assets/03af32fd-2103-497b-88a8-068518c29f5a)
  - [Evidencias](https://uniandes-my.sharepoint.com/:f:/g/personal/c_ricos_uniandes_edu_co/EsW0Ug7Wu5VGgyTUGxKUcBoB5eIsO2W3CDzoj_gdMIdvzg?e=MxUYkc)

4. **Medium Phone, 6.4in/16cm (Arm), virtual, nivel de API 35**
  - **Problemas de la prueba**
    ![image](https://github.com/user-attachments/assets/bd0f25ec-d9d3-406f-8b7c-1be917098a55)
  - **Accesibilidad**
    ![image](https://github.com/user-attachments/assets/7289c37a-e06d-4c76-9c8f-e86fb05f3b5a)
  - [Evidencias](https://uniandes-my.sharepoint.com/:f:/g/personal/c_ricos_uniandes_edu_co/EopGnIcnqmJJl7INo5PU3a8B6p0Wf2F07WOWF2BqRz3jtA?e=8eKn1S)

5. **Galaxy A12, nivel de API 31**
  - **Problemas de la prueba**
    ![image](https://github.com/user-attachments/assets/4273a113-2d9a-45dc-af27-fa008e59bb48)
  - **Accesibilidad**
    ![image](https://github.com/user-attachments/assets/062a042e-ce98-4fca-8fad-c1e5e7311d02)
  - [Evidencias](https://uniandes-my.sharepoint.com/:f:/g/personal/c_ricos_uniandes_edu_co/EgtS9v8-4ZZHtQahNLc5gj0BceJYP2Eo3LXbEdtbWfTKvA?e=aXJauZ)

6. **Redmi 6A, nivel de API 27**
  - **Accesibilidad**
    ![image](https://github.com/user-attachments/assets/d200b7fb-db60-44ee-aa11-7a5c6682df16)
  - [Evidencias](https://uniandes-my.sharepoint.com/:f:/g/personal/c_ricos_uniandes_edu_co/Eg3t1Mzktj9NnFbS_TfasbcBW98t4Ivy1Ziv3bqat_A3dg?e=5hbc2H)

## Listado de bugs reportados relacionados con accesibilidad

| Nombre | Estado | Link |
| --- | --- | --- |
| Al cambiar al tema oscuro, las opciones del menú no se muestran con el color esperado | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/92)  |
| Al cambiar al tema oscuro, el texto del listado de álbumes no se muestra con el color esperado | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/93)  |
| Al cambiar al tema oscuro, el texto del listado de coleccionistas no se muestra con el color esperado | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/94)  |
| Al cambiar al tema oscuro, el texto del listado de artistas no se muestra con el color esperado | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/95)  |
| Ajuste Accesibilidad para el menú | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/102)  |
| Ajuste Accesibilidad para el listado de álbumes - tema claro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/103)  |
| Ajuste Accesibilidad para comentarios de álbum - tema claro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/104)  |
| Ajuste Accesibilidad para el listado de coleccionistas - tema claro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/105)  |
| Ajuste Accesibilidad para el listado de artistas - tema claro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/106)  |
| Ajuste Accesibilidad para el listado de artistas - tema oscuro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/107)  |
| Ajuste Accesibilidad para detalles generales de álbum - tema oscuro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/108)  |
| Ajuste Accesibilidad para detalles artista - tema oscuro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/109)  |
| Ajuste Accesibilidad para comentarios de álbum - tema oscuro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/110)  |
| Ajuste Accesibilidad para el listado de coleccionistas - tema oscuro | Solucionado | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/111)  |
| Accesibilidad / Text Contrast para TextInputLayout > TextInputEditText - Tema Claro | Pendiente | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/133)  |
| Accesibilidad / Editable Item Label para TextInputLayout > AutoCompleteTextView | Pendiente | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/134)  |