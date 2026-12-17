# Cobertura curricular 2026 · Matemática EPJA

Autodiagnóstico de cobertura curricular para 3NB, 1NM y 2NM, basado en los Objetivos de Aprendizaje oficiales del MINEDUC (Bases Curriculares EPJA, pp. 67–69) y los indicadores pedagógicos propuestos a partir de las rutas y planificaciones 2026.

## Uso local

No requiere dependencias ni compilación. Abre `index.html` en un navegador o ejecuta desde la raíz:

```bash
python -m http.server 8000
```

Luego visita http://localhost:8000.

## Estructura

- `index.html`: aplicación principal, selección de OA prioritarios, registro, reflexión y pauta imprimible.
- `official.js`: 22 OA oficiales y 67 indicadores específicos.
- `style.css`: interfaz adaptable y estilos de impresión.
- `registro-por-unidad.html`, `plans.js`, `routes.js`: versión previa por unidad.
- `registro-anterior.html`: versión inicial por OA.

La cobertura se calcula sobre los OA prioritarios seleccionados. Unidad 0 se considera en los tres niveles; Unidad 6 de 2NM se excluye por cierre anticipado.

Los datos se guardan localmente en el navegador. El respaldo JSON se puede importar desde «Datos y respaldos». No subas respaldos con evaluaciones o reflexiones personales a este repositorio público. Para recuperar un registro en otra dirección o navegador, importa el respaldo de la misma versión.

Fuente oficial: [Bases Curriculares EPJA — MINEDUC](https://www.curriculumnacional.cl/sites/default/files/adjuntos/recursos/2025-03/Decreto-10_07-JUN-2024%20EPJA.pdf).
