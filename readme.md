# Ejercicio: Patrón Proxy en Java

## 🎭 Contexto del Problema

Tenemos un servicio `Image` que carga una imagen desde disco, una operación costosa. Queremos postponer esta carga hasta que sea absolutamente necesario (carga perezosa - lazy loading). Además, queremos controlar el acceso al objeto real.

## 🎯 Tu Tarea

Transformar el código usando el **Patrón Proxy** para implementar carga perezosa (lazy loading) y controlar el acceso a los objetos costosos.

## 📋 Instrucciones Paso a Paso

### Paso 1: Crea la Clase Proxy

Crea una clase `ProxyImage` que implemente la interfaz `Image`:

```java
public class ProxyImage implements Image {
    private RealImage realImage;
    private String filename;
    
    public ProxyImage(String filename) {
        this.filename = filename;
    }
}
```
### Paso 2: Implementa la Lógica de Carga Perezosa

En el método display() del ProxyImage, implementa la carga perezosa:
```java
@Override
public void display() {
    if (realImage == null) {
        realImage = new RealImage(filename); // Carga solo cuando es necesario
    }
    realImage.display(); // Delega al objeto real
}
```
### Paso 3: Modifica el Código Cliente

En la clase Main, cambia la creación de objetos para usar el Proxy en lugar del objeto real directamente:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Application started.");
        
        // Usando Proxy - la carga no ocurre inmediatamente
        Image image = new ProxyImage("photo.jpg");
        System.out.println("Proxy created, but RealImage not loaded yet.");
        
        // La carga solo ocurre aquí, cuando realmente necesitamos mostrar la imagen
        image.display();
        
        // Segunda llamada - ya está cargada, no se vuelve a cargar
        System.out.println("Second call:");
        image.display();
    }
}
```
### 🤔 Preguntas de Análisis

* Carga Perezosa: ¿Cuándo se ejecuta el constructor de RealImage en el código original vs en el código con Proxy?
Código original: Se ejecuta inmediatamente en el instante en que se instancia new RealImage("photo.jpg"), cargando el archivo desde disco aunque nunca se llegue a mostrar.

Código con Proxy: El constructor de RealImage se retrasa hasta la primera invocación de image.display() cuando realImage == null, evitando trabajo costoso durante la inicialización.

* Transparencia: ¿El código cliente necesita saber si está trabajando con un Proxy o con el objeto real? ¿Por qué?
No, porque tanto ProxyImage como RealImage implementan exactamente la misma interfaz (Image). El cliente (Main) manipula una referencia de tipo Image e invoca display() de forma uniforme sin conocer ni depender de la implementación concreta que hay detrás.

* Rendimiento: ¿Qué ventajas de rendimiento ofrece el patrón Proxy en este escenario?
Reduce el tiempo de arranque de la aplicación, ahorra memoria RAM y evita operaciones costosas de entrada/salida (lectura de disco o red) cuando una imagen no llega a visualizarse, además de reutilizar la instancia ya cargada en memoria en llamadas posteriores sin volver a leer el archivo.

* Control de Acceso: Además de la carga perezosa, ¿qué otros tipos de control podríamos implementar en el Proxy? (Ej: verificación de permisos, logging, cache)
Se puede agregar control de permisos/autenticación antes de permitir ver el recurso (Proxy de Protección), caché en memoria para múltiples recursos ya solicitados (Proxy de Caché), registro de auditoría o métricas de acceso (Proxy de Logging) y comunicación remota hacia servidores externos (Proxy Remoto).

* Principio SOLID: ¿Qué principio SOLID se aplica aquí al permitir que el Proxy y el RealImage implementen la misma interfaz?
Se aplica principalmente el Principio de Sustitución de Liskov (LSP), ya que cualquier objeto RealImage puede ser sustituido por un ProxyImage sin alterar el comportamiento esperado por el cliente, junto con el Principio de Inversión de Dependencias (DIP) y el Principio Abierto/Cerrado (OCP) al depender de la abstracción

### 🧪 Pruebas a Realizar

Ejecuta el código para verificar que:

Sin Proxy: El mensaje "Loading image..." aparece inmediatamente al crear el objeto
Con Proxy: El mensaje "Loading image..." aparece solo al llamar a display()
Múltiples llamadas: La carga solo ocurre una vez, incluso con múltiples llamadas a display()

### 💡 Escenarios de Extensión

Considera cómo extenderías este patrón para:

Proxy de Protección: Verificar permisos antes de cargar/mostrar la imagen
Proxy de Cache: Almacenar en cache imágenes ya cargadas
Proxy de Logging: Registrar cada vez que se accede a una imagen
Proxy Remoto: Acceder a imágenes en servidores remotos