# Cómo contribuir

Gracias por tu interés en los proyectos de **Cerberus Soluciones**.

## Flujo

1. Abre primero un issue describiendo el cambio (bug o propuesta), salvo que sea trivial.
2. Trabaja en una rama con prefijo: `feat/`, `fix/`, `chore/`, `docs/` o `refactor/`.
3. Usa [Conventional Commits](https://www.conventionalcommits.org/): `tipo(scope): descripción`.
4. Abre un Pull Request contra `main` y espera que el CI pase en verde.

## Estándares

- **Python**: type hints estrictos; `Decimal` para valores financieros (nunca `float`); sin `except:` desnudo; sin `print()` de depuración (usa `logging`); timestamps *timezone-aware* (`America/Santiago`).
- **TypeScript**: sin `any`.
- **Secretos**: nunca los incluyas. Los repos rechazan pushes con *secret scanning* + *push protection*.

## Licencia

Al contribuir aceptas que tu aporte se publique bajo la licencia del repositorio (MIT, salvo indicación contraria).
