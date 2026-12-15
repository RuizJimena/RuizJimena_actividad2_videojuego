# Sistema de Personajes de Videojuego RPG

Simulador de personajes de rol por turnos en Python que aplica clases abstractas, interfaces, herencia múltiple, mixins y polimorfismo.

## Qué hace el código

* Ofrece un menú interactivo en consola con 5 opciones: crear personaje, ver personajes, simular batalla, ver estadísticas y salir.
* Solicita tipo (`Guerrero`, `Mago`, `Arquero` o `Sanador`), nombre y estadísticas base positivas (salud máxima, ataque base y defensa base), validando entradas y capturando errores con `try/except`.
* Muestra la lista de personajes registrados junto con su inventario y permite simular batallas por turnos entre dos equipos formados aleatoriamente usando `batalla(equipo1, equipo2)` con polimorfismo puro.
* Calcula y muestra el total de personajes creados y cuántos hay por cada clase.

## Estructura

* `main.py`
* `clases/`
  * `__init__.py`
  * `personaje.py`
  * `interfaces.py`
  * `mixins.py`
  * `clases_concretas.py`[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)

## Clases, interfaces y mixins

* `Personaje`: clase abstracta (`ABC`) con `atacar()`, `usar_habilidad_especial()` y `obtener_clase()` abstractos, y métodos concretos como `recibir_dano()`, `defender()`, `curar()`, `subir_nivel()`, `esta_vivo()`, `mostrar_info()` y `__str__()`.
* `IAtacante`, `IDefensor`, `ICurable` e `IHabilidadEspecial`: interfaces abstractas que definen los contratos de ataque, defensa, curación/revivir y habilidades especiales.
* `LogMixin` e `InventarioMixin`: mixins transversales para imprimir registros de acciones (`log()`) y gestionar ítems (`agregar_item()`, `usar_item()`, `listar_inventario()`).
* `Guerrero`, `Mago`, `Arquero` y `Sanador`: clases concretas con herencia múltiple que implementan sus respectivas interfaces, mixins y comportamientos de combate[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

## Ejecución

Abre la carpeta `videojuego_rpg` en Visual Studio Code y ejecuta:

```bash
python3 main.py
