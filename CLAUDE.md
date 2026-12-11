# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single static file, `formulario.html`: a contact form (primer nombre, segundo nombre, teléfono) with HTML, CSS and JS all inline. No build step, dependencies, package manager, linter or tests. It is not a git repository.

To run it, open the file in a browser (`start formulario.html` on Windows).

## Architecture

- **Validation is native HTML**: `required` and `pattern` attributes on the inputs. There is no custom validation JS, so change rules by editing the `pattern` (and its `title`, which is the error message) rather than adding script.
  - Names: letters (including accents, ñ, ü) and spaces. Segundo nombre is optional, so its pattern uses `*` instead of `+`.
  - Teléfono: `\+?[0-9]{7,15}`.
- **Submit is client-only**: the script calls `e.preventDefault()`, then shows the captured values in `#resultado`. Nothing is sent anywhere. The `reset` event hides `#resultado` again.
- **`#resultado[hidden] { display: none; }`** is intentional: the element's own `display` rules would otherwise override the browser's default `hidden` behaviour.

## Conventions

- UI text and `lang="es"` are in Spanish; keep new labels, messages and `title` hints in Spanish.
