# hello-world-git

Repositorio histórico de prácticas de Git, Markdown y HTML. Conserva los ejercicios originales y ramas de pruebas técnicas posteriores. No es un repositorio de despliegue ni una fuente de versiones de producción.

## Estructura

- `index.html`: ejemplo HTML.
- `README.MD`: ejercicios de Markdown, conservados a continuación.
- `.github/workflows/`: automatizaciones históricas de pruebas; revisar antes de ejecutar o abrir pull requests.

Las ramas originales y sus historiales se conservan. No utilizar credenciales reales, datos de producción ni artefactos privados en este repositorio público.

## Ejercicios originales

# Version del curso
version: 1.2.2
# Cabeceras
# Cabecera H1
## Cabecera H2
### Cabecera H3
#### Cabecera H4
##### Cabecera H5
###### Cabecera H6
SOY UN README  ;)

# underline
underline 1
----------
underline2
========

# Enfasis
- formato *Italica* de la primera forma
- formato _Italica_ de la segunda forma
- formato **Bolt o strong** de la primer forma
- formato __Bolt o strong__ de la segunda forma
- formato ~~Tachado~~ (alt gr + 4)

# Listas
1. Esto es una item en formato (ol)
2. Esto es una item en formato (ol)
3. Esto es una item en formato (ol)
- Esto es un item en formato (ul)
- Esto es un item en formato (ul)
- Esto es un item en formato (ul)

# Links
- <a href="https://www.google.com">Esto es un link HTML</a>
- [Esto es un link MarkDowm](https://www.google.com)
- [Esto es un link MarkDowm al Index](index.html)

# Imagenes
![GitHugLogo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

# Snippes
Ejemplo Json
```Json
[
  {
    "title": "apples",
    "count": [12000, 20000],
    "description": {"text": "...", "sensitive": false}
  },
  {
    "title": "oranges",
    "count": [17500, null],
    "description": {"text": "...", "sensitive": false}
  }
]
```
Ejemplo JavaScript
```JavaScript
function $initHighlight(block, cls) {
  try {
    if (cls.search(/\bno\-highlight\b/) != -1)
      return process(block, true, 0x0F) +
             ` class="${cls}"`;
  } catch (e) {
    /* handle exception */
  }
  for (var i = 0 / 2; i < classes.length; i++) {
    if (checkCondition(classes[i]) === undefined)
      console.log('undefined');
  }

  return (
    <div>
      <web-component>{block}</web-component>
    </div>
  )
}

export  $initHighlight;
```

# Columnas
| Nombre | Apellido | Documento Nro: 
| ------ | ---------| ----------
|Carlos | Rieta | 5454544544
emilia | Garcia| 54544454
Jesus|Londoño|65466

# Cita
> Esto es una cita.

Con doble enter nos reconoce otra linea asi no lo escribe junto la cita.
> Esto es otra cita. :)

# Separadores horizontales
Texto separado con guiones

----

Texto separado con Guio bajo

___
Texto separado por asterisco

***
Siempre hay que dejar doble enter para que no sea underline
------------------------------

# Espacios

Esto es un parrafo.

Esto es un parrafo.

Esto es un parrafo.
