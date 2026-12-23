# Balance 1.0

Controla tu dinero. Construye tu futuro.

Aplicación web de finanzas personales con acceso privado por correo y contraseña. Funciona en Mac, iPhone y iPad con conexión a internet. Los datos se guardan en el proyecto Supabase ya configurado; no contiene credenciales de administrador ni contraseñas.

## Publicación en GitHub Pages

1. Crea un repositorio nuevo llamado `balance` (independiente de MIR Tracker). Para publicar con GitHub Pages en un plan gratuito, el repositorio de código debe ser público. Las cifras de tus finanzas NO forman parte del código; se consultan tras iniciar sesión y Supabase aplica las políticas RLS ya creadas.
2. En la pestaña Code, pulsa **Add file → Upload files**. Sube todos los archivos de esta carpeta, directamente en la raíz (no el ZIP ni la carpeta contenedora). Confirma con **Commit changes**.
3. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/(root)`, y pulsa **Save**.
4. Espera la publicación y abre la dirección indicada por GitHub Pages. Inicia sesión con el usuario privado que ya creaste en Supabase.
5. En iPhone o iPad, abre la web en Safari y usa Compartir → Añadir a pantalla de inicio. En Mac, abre la web en Safari y usa Archivo → Añadir al Dock (si está disponible).

## Primeros pasos

- Crea una cuenta bancaria o efectivo e introduce el saldo de partida anterior a los movimientos que vas a registrar. Si vas a registrar movimientos desde enero, utiliza su saldo de partida al comienzo de enero y no el saldo posterior a esos movimientos.
- Crea las categorías iniciales desde Inicio o Ajustes; puedes editarlas y crear otras.
- Registra gastos, ingresos y transferencias. Una transferencia entre dos cuentas no es un gasto ni un ingreso: mueve el saldo entre ellas.
- Define límites por categoría en Presupuesto y revisa el resultado mensual. Los gastos sin presupuesto se muestran por separado.
- Los objetivos de ahorro y el capital pendiente de deudas se actualizan manualmente y no alteran automáticamente el saldo de las cuentas.
- Utiliza Ajustes para exportar movimientos en CSV compatible con Excel (separador `;`), o una copia JSON de todos tus registros. No hay importación ni restauración automática en esta versión.

## Seguridad y alcance

El cliente usa la clave pública `sb_publishable` y las seis tablas creadas previamente (`accounts`, `categories`, `transactions`, `budgets`, `goals`, `debts`). No hay registro de nuevos usuarios en la app; el servidor debe conservar las políticas RLS y registro público desactivado. No se debe incorporar jamás una clave `service_role`, una clave secreta ni la contraseña de la base de datos. El SDK de Supabase se carga desde el CDN oficial documentado y la app necesita internet para funcionar. El Service Worker solo almacena los archivos estáticos de la interfaz, no las respuestas de Supabase. Se conserva localmente la sesión de autenticación; cierra sesión en dispositivos compartidos.

La versión 1.0 no programa gastos recurrentes, no conecta con bancos, no genera amortizaciones automáticamente ni permite restaurar copias automáticamente. Las actualizaciones del código no deberían modificar la base de datos, siempre que se mantenga el mismo proyecto y esquema. No borres las tablas para actualizar la app.
