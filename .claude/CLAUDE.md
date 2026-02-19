# LLM Comparison Demo

## Estructura del proyecto
- /frontend → React + Tailwind
- /backend → FastAPI
- /data → JSON con datos de modelos
- .claude/skills/ → Skills disponibles para subagentes

## Skills disponibles
- web-design-guidelines → usar en agente Frontend
- fastapi-templates → usar en agente Backend  
- code-review-excellence → usar en agente Reviewer
- python-testing-patterns → usar en agente Tester

## Reglas globales
- Sin base de datos, todo en memoria
- Los subagentes deben leer su skill ANTES de escribir código
- No inventar métricas de modelos, usar null si no hay dato
- CORS configurado para localhost en desarrollo