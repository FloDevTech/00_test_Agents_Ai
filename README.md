# 00_test

Proyecto de laboratorio para aprender a trabajar con **skills**, **agentes** y **subagentes** en entornos de desarrollo asistido por IA como **Codex** y **OpenCode**.

La idea de este repositorio no es construir una aplicación grande, sino practicar una base importante: cómo darle contexto, reglas y herramientas reutilizables a un agente para que trabaje mejor y de forma más consistente.

## Objetivo

Este proyecto sirve como espacio de práctica para:

- Definir reglas de trabajo en `AGENTS.md`.
- Crear y documentar skills locales en formato `SKILL.md`.
- Probar cómo un agente interpreta instrucciones de proyecto.
- Entender cuándo conviene usar agentes o subagentes para dividir tareas.
- Practicar ejemplos simples en Python y notebooks.
- Preparar una base reutilizable para flujos similares en Codex y OpenCode.

## Estructura del proyecto

```text
.
├── AGENTS.md
├── .gitignore
├── skills/
│   ├── github-pr-git-best-practices/
│   │   └── SKILL.md
│   └── python-docstring-assistant/
│       └── SKILL.md
└── src/
    ├── lab/
    │   └── test.ipynb
    └── utils/
        ├── __init__.py
        ├── test.py
        └── utiles1.py
```

## Componentes principales

### `AGENTS.md`

Define reglas operativas para los agentes que trabajen dentro del repositorio. Incluye convenciones de ingeniería, comandos sugeridos, criterios para commits y lineamientos generales de arquitectura.

Este archivo es importante porque funciona como el plano de obra: antes de escribir código, el agente debería entender cuáles son las reglas del terreno.

### `skills/`

Contiene skills locales reutilizables.

#### `github-pr-git-best-practices`

Skill orientada a buenas prácticas para ramas, commits convencionales y pull requests en GitHub.

Incluye reglas como:

- Usar ramas con formato `type/short-description`.
- Mantener PRs enfocados en un solo objetivo.
- Usar commits convencionales.
- Evitar atribución automática o `Co-Authored-By`.
- Preparar descripciones de PR con resumen, riesgos, validación y rollback.

#### `python-docstring-assistant`

Skill orientada a mejorar documentación de funciones Python usando docstrings estilo Google.

Define que cada función documentada debería incluir:

- Resumen claro.
- Sección `Args`.
- Sección `Returns` cuando corresponda.
- Sección `Raises` si aplica.
- Ejemplo de uso realista.

### `src/`

Contiene ejemplos mínimos para probar el flujo.

- `src/utils/utiles1.py`: función `suma(a, b)` con tipado y docstring.
- `src/utils/test.py`: script simple para probar la función `suma`.
- `src/lab/test.ipynb`: notebook de laboratorio para experimentar con imports y ejecución interactiva.

## Ejemplo de uso

Desde la raíz del proyecto, podés ejecutar el ejemplo Python:

```bash
python src/utils/test.py
```

Salida esperada:

```text
3
```

También podés abrir el notebook:

```text
src/lab/test.ipynb
```

y probar la función `suma` de forma interactiva.

## Qué se aprende con este repo

Este repositorio apunta a practicar un concepto clave: **la IA no reemplaza la dirección técnica**.

El humano define:

- Qué reglas importan.
- Qué contexto necesita el agente.
- Qué tareas se pueden delegar.
- Qué criterios de calidad se deben respetar.

El agente ejecuta mejor cuando tiene buenas instrucciones. Es así de fácil: sin contexto, el agente improvisa; con contexto, puede colaborar de forma mucho más profesional.

## Flujo sugerido de práctica

1. Leer `AGENTS.md` y entender las reglas del proyecto.
2. Revisar cada `SKILL.md` dentro de `skills/`.
3. Pedirle a Codex u OpenCode que modifique una función Python.
4. Verificar si aplica la skill `python-docstring-assistant`.
5. Pedir ayuda para preparar una rama o PR.
6. Verificar si aplica la skill `github-pr-git-best-practices`.
7. Comparar el comportamiento entre Codex y OpenCode.

## Ideas para extender el laboratorio

- Agregar más funciones Python en `src/utils/`.
- Crear tests automatizados con `pytest`.
- Agregar una skill para testing.
- Agregar una skill para revisión de arquitectura.
- Documentar ejemplos concretos de prompts útiles.
- Crear una carpeta `docs/` con notas sobre agentes, subagentes y delegación.
- Agregar ejemplos equivalentes para otros lenguajes o stacks.

## Estado actual

El proyecto está en una etapa inicial de aprendizaje y experimentación. La estructura ya permite practicar reglas de agente, skills locales y pequeños ejemplos de código.

## Licencia

Este proyecto se puede usar como laboratorio personal o base de aprendizaje. Si querés publicarlo para terceros, agregá una licencia explícita como `MIT`, `Apache-2.0` o la que corresponda.
