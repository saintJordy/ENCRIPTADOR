# Encriptador de texto

Aplicación web que **cifra y descifra texto en el navegador**, sin servidor y sin dependencias.

![vista de la aplicación](docs/captura.png)

## Qué hace

- **Encriptar** un texto y **desencriptar** el resultado.
- Cifrado por sustitución: cada vocal se reemplaza por una sílaba.

  | Letra | Se reemplaza por |
  |---|---|
  | e | enter |
  | i | imes |
  | a | ai |
  | o | ober |
  | u | ufat |

  Ejemplo: `hola` → `hoberlai`, y de vuelta `hoberlai` → `hola`.
- Botón **Copiar** para llevar el resultado al portapapeles.
- Validación: solo admite letras minúsculas y sin acentos.

Todo ocurre en el navegador: **el texto nunca se envía a ningún servidor**.

## Cómo usarlo

No requiere instalación ni compilación:

1. Descarga el repositorio (botón **Code → Download ZIP**) o clónalo.
2. Abre `index.html` con tu navegador.

También funciona publicado en GitHub Pages: las rutas de `style.css` y `script.js` son
relativas, así que la aplicación carga igual desde la web.

## Estructura

```
index.html   Estructura de la página
style.css    Estilos
script.js    Lógica de cifrado, descifrado, validación y copiado
docs/        Capturas de pantalla
```

## Stack

HTML5 · CSS3 · JavaScript (sin frameworks ni librerías externas).

## Autor

**Jorge Eliecer Laguna Arenas** — Enfermero profesional con formación en Análisis y
Desarrollo de Software.

- GitHub: https://github.com/saintJordy
- Correo: jorgeuke@gmail.com
- LinkedIn: https://www.linkedin.com/in/jorge-eliecer-laguna-arenas-86876359

## Licencia

MIT. Ver el archivo [LICENSE](LICENSE).
