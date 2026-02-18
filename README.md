# Memopoints (operativo)

Este proyecto trae un **index.html listo para usar** (sin build) con un panel para:

- Alta de médicos (por círculo: profesional / avanzado / élite)
- Registrar **prescripción** (monto MXN) y calcular puntos automáticamente
- Aplicar **canjes** de beneficios (descuenta puntos)
- Exportar movimientos (CSV) y respaldo completo (JSON)
- Importar JSON y restaurar datos

## Cómo usarlo

1) Descomprime el zip  
2) Abre `index.html` con doble clic (**requiere internet** para cargar React/Tailwind desde CDN)

> Recomendado: abrir con servidor local para evitar bloqueos del navegador.

### Servidor local (Windows)

Abre CMD dentro de la carpeta y corre:

- Si tienes Python:
`python -m http.server 5500`

Luego abre en tu navegador:
`http://localhost:5500/`

## Datos

- Se guardan en tu navegador (localStorage).
- Usa **Exportar JSON** para respaldar y **Importar JSON** para restaurar.
