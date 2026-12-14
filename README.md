# BarberiaFX — Sistema de precios por servicio y tipo de cliente

Aplicación JavaFX para una barbería: catálogo de servicios con **precio base** y cuatro tipos de
cliente (**Estándar, Black, Platinum, VIP**), cada uno con su propio descuento.
Los datos se guardan en una base de datos **MySQL** a través de clases **DAO** con JDBC.

## Requisitos
- **JDK 25 o superior** (JavaFX 27 está compilado para Java 25).
- SDK de JavaFX 27 (`openjfx-27_0_1_1_windows-x64_bin-sdk.zip`) descomprimido, por ejemplo en `C:\javafx-sdk-27.0.1.1`.

## Base de datos (MySQL)
Los datos viven en un servidor **MySQL** (base `barberia`, tablas `servicio` y `descuento`).
La aplicación crea la base, las tablas y los datos iniciales sola la primera vez que se abre.

1. Instala MySQL Community Server y anota la contraseña de `root`.
2. Descarga el driver *Connector/J* (jar) y agrégalo al proyecto (IntelliJ: Project Structure → Libraries; scripts: carpeta `lib/`).
3. Edita `config.properties` (host, puerto, usuario y **clave**).
4. Con MySQL encendido, ejecuta la app.

Los DAO de archivo CSV siguen en el proyecto (`ServicioDAOArchivo`, `DescuentoDAOArchivo`) y las pruebas de la lógica los usan.

## Ejecutar
**Windows:** edita `JAVAFX_LIB` en `compilar-y-ejecutar.bat` y haz doble clic.
**Linux/macOS:** `JAVAFX_LIB=/ruta/javafx-sdk-27.0.1.1/lib ./compilar-y-ejecutar.sh` (con el SDK de tu sistema).

**IntelliJ / Eclipse:** abre la carpeta como proyecto, marca `src/main/java` como *Sources* y
`src/main/resources` como *Resources*, agrega `javafx-sdk-27.0.1.1/lib` como librería y usa estas VM options:
```
--module-path "C:\javafx-sdk-27.0.1.1\lib" --add-modules javafx.controls,javafx.fxml
```
Clase principal: `com.barberia.Main`. Directorio de trabajo: la raíz del proyecto (ahí vive `datos/`).

## Estructura
```
src/main/java/
  module-info.java
  com/barberia/
    Main.java                  arranque JavaFX
    AppContext.java            DAO + calculadora + listas observables compartidas
    modelo/                    CategoriaServicio, TipoCliente, Servicio, PerfilDescuento, Cotizacion
    dao/                       ServicioDAO, DescuentoDAO (interfaces)
                               ServicioDAOArchivo, DescuentoDAOArchivo (CSV), ArchivoDAOBase, DaoException
    logica/CalculadoraPrecios  reglas de precio
    controlador/               Principal, Cotizador, Catalogo, Descuentos
    util/                      Formato ($12.000, 15%), Celdas (formato de tablas)
src/main/resources/com/barberia/vista/   principal / cotizador / catalogo / descuentos .fxml + estilos.css
src/test/java/.../PruebasPrecios.java    pruebas sin dependencias
datos/                         "base de datos": servicios.csv y descuentos.csv (se recrean si faltan)
```

## Regla de precios
```
subtotal  = suma de los precios base
descuento = subtotal × % servicio del tipo
          + subtotal × % combo del tipo        (solo con 2 o más servicios)
total     = subtotal − descuento               (cada descuento se redondea al peso)
```
Valores iniciales (editables en la pestaña *Descuentos por cliente*):

| Tipo     | % servicio | % combo adicional |
|----------|-----------:|------------------:|
| Estándar |          0 |                 0 |
| Black    |          5 |                 3 |
| Platinum |         10 |                 5 |
| VIP      |         15 |                10 |

Ejemplo: Corte clásico ($12.000) + Perfilado de barba ($8.000) = $20.000 →
Estándar **$20.000** · Black **$18.400** · Platinum **$17.000** · VIP **$15.000**.

## Pestañas
1. **Cotizador** – elige tipo de cliente y servicios; ve subtotal, descuentos, total y una comparación entre los 4 tipos.
2. **Catálogo de precios** – crear, editar y eliminar servicios (se guarda en `datos/servicios.csv`).
3. **Descuentos por cliente** – editar los porcentajes (se guarda en `datos/descuentos.csv`).

## Pruebas de la lógica
```
javac -d out --module-path <JAVAFX_LIB> $(find src -name '*.java')
java --module-path "<JAVAFX_LIB>:out" -m com.barberia/com.barberia.logica.PruebasPrecios
```
Para guardar los datos en otra carpeta: `-Dbarberia.datos=C:\ruta\datos`.
