# Frontend React Core — Financiera Efectiva

Proyecto React del core bancario rediseñado visualmente para Financiera Efectiva. La intervención se limita al frontend visual; no se modificaron servicios, endpoints, hooks, rutas funcionales, autenticación ni acciones conectadas al backend.

## Referencia oficial revisada

Se tomó como referencia https://www.efectiva.com.pe/: predominio de azul institucional `#061858`, navegación limpia, enfoque en Banca por Internet, Pago Online, Cuenta de Ahorros Digital, Depósito a Plazo, Tarjeta de Débito Digital y Préstamo Efectivo.

## Alcance del rediseño

- Landing interna para personal del banco con módulos de solicitudes, evaluación, riesgos, comité, mora y reportes.
- Login core institucional con card de acceso, mensaje de seguridad y bloque abstracto profesional.
- Dashboard core con KPIs limpios, tablas profesionales, filtros ordenados y badges de estado.
- Paneles de riesgo, mora, evaluación y aprobación con mejor jerarquía visual.
- Diseño responsive para escritorio y móvil.

## Paleta aplicada

- Principal: `#061858` azul institucional.
- Secundario: `#39b54a` verde digital.
- Acento: `#1fb6aa` turquesa financiero.
- Fondo suave: `#f5f8fc`.
- Superficie: `#ffffff`.
- Texto principal: `#102033`.
- Texto secundario: `#607089`.
- Bordes: `#dbe6f2`.
- Éxito: `#16a34a`.
- Error: `#dc2626`.
- Advertencia: `#d97706`.

## Imágenes

La carpeta preparada para recursos visuales es:

```txt
public/assets/financiera-efectiva/
```

Puedes colocar ahí imágenes PNG o SVG institucionales para paneles internos, personal bancario, créditos, riesgos o reportes. La interfaz no muestra rutas ni nombres de archivo. Cuando no hay imágenes, se usan bloques abstractos profesionales generados con CSS/SVG.

## Archivos visuales principales modificados

- `src/index.css`
- `src/styles/home.css`
- `src/components/ui/Logo.jsx`
- `src/components/layout/Navbar.jsx`
- `src/components/layout/Sidebar.jsx`
- `src/pages/HomePage.jsx`
- `src/pages/LoginPage.jsx`
- `src/pages/DashboardPage.jsx`
- Componentes UI de KPIs, tablas, gráficos, badges y paneles.

## Ejecución

```bash
npm install
npm run build
npm run dev
```
