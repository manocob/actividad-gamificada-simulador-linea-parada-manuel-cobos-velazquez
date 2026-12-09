# actividad-gamificada-simulador-linea-parada-manuel-cobos-velazquez
Actividad gamificada: simulador Línea parada. Manuel Cobos Velázquez

## Idiomas
El simulador está disponible en **español**, **inglés** y **francés** (selector `ES` / `EN` / `FR` en la cabecera) e incluye un **glosario técnico visual y multilingüe** (botón 📖) con lectura en voz alta. Los términos técnicos se muestran siempre también en español, el idioma de la empresa.

La traducción se aplica a todo lo que se ve en pantalla, a los informes, a lo que se copia al portapapeles y a los PDF, sin modificar la lógica del juego: los códigos de partida, el ranking y las partidas guardadas funcionan igual en cualquier idioma.

### Añadir otro idioma sin tocar el código
1. En el juego, abre 📖 **Glosario** → **Añadir otro idioma** → **Descargar plantilla de traducción**.
2. Rellena el archivo `LineaParada_plantilla_traduccion.json`: cambia `code`, `name`, `speech` y `dir` (`rtl` para árabe) y traduce cada texto vacío. Incluye la versión inglesa como referencia (`reference_en`).
3. Vuelve a **Añadir otro idioma** → **Cargar traducción**. El idioma aparece en el selector y queda guardado en ese navegador.

Para incluir un idioma de serie, añade su objeto a `window.LP_LANGS` en el primer bloque `<script>` de `index.html`, con el mismo formato que `en`.

Licencia: Reconocimiento – NoComercial – CompartirIgual 4.0 (CC BY-NC-SA 4.0).
