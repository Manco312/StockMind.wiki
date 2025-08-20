# 📘 Guía de Estilos - Next.js

## 📂 Estructura de Proyecto
- Usar la estructura recomendada de **Next.js App Router** (`app/`) cuando sea posible.
- Componentes en `components/` deben ser **reutilizables** y nombrados en **PascalCase** (`ButtonPrimary.tsx`).
- Páginas en `app/` en **camelCase** para rutas dinámicas (`app/user/[userId]/page.tsx`).
- Hooks personalizados en `hooks/` con prefijo `use` (`useAuth.ts`).
- Utilidades/helpers en `lib/` (`lib/formatDate.ts`).
- Estilos globales en `styles/` y módulos CSS/SCSS por componente (`Button.module.css`).

---

## 📝 Convenciones de Código
- Lenguaje: **TypeScript** siempre que sea posible.
- Nombres:
  - Variables y funciones → `camelCase`
  - Componentes y clases React → `PascalCase`
  - Constantes → `UPPER_CASE`
- Importaciones: primero librerías externas, luego internas, y finalmente estilos.
- Evitar `any` en TypeScript, preferir tipados explícitos.
- Usar **ESLint + Prettier** para mantener formato consistente.

---

## 🌱 Flujo de Ramas (Git Flow Simplificado)
- `main` → rama de producción.
- `develop` → rama base de desarrollo.
- `feature/<nombre>` → nuevas funcionalidades. Ejemplo: `feature/auth-system`.
- `fix/<nombre>` → correcciones de bugs. Ejemplo: `fix/login-error`.
- `hotfix/<nombre>` → parches urgentes en `main`.

---

## 💬 Commits
Seguir [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<scope>): <descripción>
```

### Tipos comunes
| Tipo    | Uso |
|---------|-----|
| `feat`  | Nueva funcionalidad |
| `fix`   | Corrección de bug |
| `docs`  | Cambios en documentación |
| `style` | Cambios de formato (espacios, comas, etc.) |
| `refactor` | Refactorización de código |
| `test`  | Añadir o modificar tests |
| `chore` | Tareas de mantenimiento (dependencias, configs) |

### Ejemplos

```
feat(auth): añadir login con Google
fix(ui): corregir padding en botón principal
docs(readme): agregar instrucciones de instalación
```
---

## 🔀 Pull Requests
- Cada PR debe apuntar a `develop`.
- Título del PR debe seguir la misma convención que los commits.
- Descripción debe incluir:
  - **Qué se hizo**
  - **Cómo probarlo**
  - **Screenshots** (si aplica)

---

## ✅ Buenas Prácticas
- Antes de hacer commit:
  - Correr `npm run lint` y `npm run build`.
- Mantener componentes **pequeños y reutilizables**.
- No dejar código comentado innecesario.
- Revisar que no haya `console.log` en producción.
- Documentar funciones complejas con `/** */`.
