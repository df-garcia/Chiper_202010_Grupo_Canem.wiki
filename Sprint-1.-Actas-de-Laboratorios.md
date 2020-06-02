# Acta 24/01/20
* **Asistentes:** Santiago Bolaños, Daniel García, Mario Hurtado, Nicolás Potes.
* **Reporta:** Santiago Bolaños.
* En el laboratorio se desarrollaron las épicas e historias de usuario de Chiper. Estas están consignadas en la herramienta de planeación IceScrum a través del siguiente enlace: http://172.24.101.245:8080/icescrum/p/CANEM/#/project

![](https://user-images.githubusercontent.com/45070934/74115210-016a6800-4b7c-11ea-82c1-bd82ff932a81.PNG)

<br>

<br>

# Acta 31/01/20
* **Asistentes:** Santiago Bolaños, Daniel García, Mario Hurtado, Nicolás Potes.
* **Reporta:** Santiago Bolaños.
* En el laboratorio se desarrolló paso a paso una aplicación Django y se exploró el diseño de los modelos que definen la estructura de los datos almacenados.

### ENTREGABLE:

En primer lugar, para añadir measurements nos basamos en los siguientes recortes de pantalla. Como se ve, hay tres tipos de variables, y con ello, el valor de la medida, la unidad y la locación queda totalmente definida una instancia de tipo measurement.

![](https://user-images.githubusercontent.com/45070934/74115439-39be7600-4b7d-11ea-998a-38b3be06bc3c.png)
![](https://user-images.githubusercontent.com/45070934/74115467-61add980-4b7d-11ea-9298-0bc029003343.png)
![](https://user-images.githubusercontent.com/45070934/74115503-830ec580-4b7d-11ea-8b35-0f0f2bb84a9e.png)

En el último recorte de pantalla se evidencian las 6 medidas creadas. Ahora bien, para crear instancias de tipo alarm basta con seleccionar la opción Add en la pestaña ALARMS en la página del administrador, y luego seleccionar las medidas asociadas a esta. De esta manera, la relación MANY TO MANY se hace evidente en los siguientes recortes:

![](https://user-images.githubusercontent.com/45070934/74115521-9e79d080-4b7d-11ea-8f05-64177804b1b8.png)
![](https://user-images.githubusercontent.com/45070934/74115534-a9ccfc00-4b7d-11ea-9f1a-262df4dd081e.png)
![](https://user-images.githubusercontent.com/45070934/74115541-b4879100-4b7d-11ea-933a-ec611b54a1c0.png)

En el último recorte se ven los registros de las alarmas creadas. Por defecto sale una fecha ya que se decidió que el rotulador de cada alarma fuera la fecha en la que fue generada. Al finalizar el proceso la página principal del administrador tiene el aspecto mostrado en el siguiente recorte:

![](https://user-images.githubusercontent.com/45070934/74115576-d123c900-4b7d-11ea-85d9-c49377469b68.png)

<br>

<br>

# Acta 07/02/20
* **Asistentes:** Santiago Bolaños, Daniel García, Mario Hurtado, Nicolás Potes.
* **Reporta:** Santiago Bolaños.
* En el laboratorio se configuró la aplicación para conectarla a una base de datos PostgreSQL. Además, se realizaron operaciones básicas CRUD para crear vistas y otras funcionalidades.

### ENTREGABLE

**1.** measurement/views.py

`from .logic.logic_measurements import get_all_measurements`

`from django.http import HttpResponse`

`from django.core import serializers`

`def get_measurements(request):`

    measurements = get_all_measurements()

    measurement_list = serializers.serialize('json', measurements)

    return HttpResponse(measurement_list, content_type='application/json')

**2.** measurement/logic/logic_measurements.py

`from ..models import Measurement`

`def get_all_measurements():`

    `return Measurement.objects.all()`

**3.** measurement/urls.py

`from django.urls import path`

`from . import views`

`urlpatterns = [`

    `path('list/', views.get_measurements, name='measurementList')`
`]`

**4.** monitoring/urls.py

`from django.contrib import admin`

`from django.urls import path`

`from django.contrib import admin`

`from django.urls import path, include`

`from . import views`

`urlpatterns = [`

    `path('admin/', admin.site.urls),`

    `path('home/', views.home, name='home'),`

    `path('variables/', include('variables.urls')),`

    `path('measurements/', include('measurements.urls')),`
`]`

**5.** Pantallazo

![](https://user-images.githubusercontent.com/45070934/74115967-7a1ef380-4b7f-11ea-950f-117d0f287c0d.png)

<br>

<br>

# Acta 09/02/20: Planeación y avance Sprint 1

* **Asistentes:** Santiago Bolaños, Daniel García, Mario Hurtado, Nicolás Potes.
* **Reporta:** Mario Hurtado.

### Tareas pendientes

1. Agregar atributos al diagrama de dominio (Nicolás Potes)

1. Hacer una primera versión del diagrama de componentes (Mario Hurtado)

1. Hacer una primera versión del diagrama de despliegue (Daniel García)

1. Hacer una primera versión del diagrama de contexto (Santiago Bolaños)

1. Consolidación diagramas (Todo el grupo)

1. Subir a la Wiki las normas del conformación del grupo, DoR y DoD (Nicolás Potes)

1. Subir a la Wiki las restricciones de negocio (Daniel García)

1. Subir a la Wiki los motivadores de negocio (Mario Hurtado)

1. Dejar IceScrum listo para la entrega (Santiago Bolaños)

<br>

<br>


# Acta 14/02/20
* **Asistentes:** Santiago Bolaños, Daniel García, Mario Hurtado, Nicolás Potes.
* **Reporta:** Daniel García.
* En el laboratorio se empleó la retrospectiva Estrella de Mar para hacer un análisis y reflexión sobre las cosas que: Hay que empezar a hacer, hacer más de, Seguir haciendo, hacer menos de y dejar de hacer. Estas características serán tenidas en cuenta para los Sprint posteriores. El resultado se muestra a continuación:

![Image (1)](https://user-images.githubusercontent.com/53870195/74537145-843a4c80-4f07-11ea-9a64-6339dff79159.jpeg)

* Por otro lado, las acciones identificadas para el sprint 2 son las siguientes:

1) Planear actividades de reunión semanales.
2) Asistir a todas las sesiones de clase magistral de curso.
3) Cumplir con las actividades individuales a tiempo.
4) Reportar al grupo acciones de desarrollo por medio de los canales establecidos.
5) Dividir la carga de trabajo de forma equitativa.
6) Respetar las fechas de inicio y finalización de las actividades planeadas.