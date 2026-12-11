# AgroGranja Manager en la nube (paso a paso)

Con esto, trabajadores y clientes entran desde cualquier celular o computadora, cada uno con su cuenta, y todos ven los mismos datos.

## 1. Crear la base de datos (gratis)
1. Entra a https://supabase.com y crea una cuenta y un proyecto nuevo (guarda la contraseña que te pida).
2. Menú **Authentication → Sign In / Providers → Email**: **desactiva "Confirm email"** y guarda.
3. Menú **SQL Editor → New query**: pega todo el contenido de `supabase.sql` y pulsa **Run**.

## 2. Conectar la página
1. En Supabase: **Project Settings → API**. Copia **Project URL** y la clave **anon public**.
2. Abre `index.html` con el Bloc de notas y busca `PEGA_AQUI`. Reemplaza las dos frases por tu URL y tu clave (dentro de las comillas). Guarda.

## 3. Publicar la página
Sube la carpeta a un hosting gratis, por ejemplo **Netlify** (https://app.netlify.com/drop, arrastras la carpeta) o Cloudflare Pages o GitHub Pages. Te dan un enlace que funciona en cualquier aparato.

## 4. Crear al administrador
1. Abre tu enlace y pulsa **¿Eres cliente? Crea tu cuenta**. Regístrate con el usuario `admin`.
2. En Supabase, **SQL Editor**, ejecuta:
   `update profiles set rol = 'admin' where usuario = 'admin';`
3. Cierra sesión y vuelve a entrar. Ya eres administrador.
   (Si ya usabas la app en ese mismo navegador, tus datos locales se suben solos la primera vez.)

## 5. Trabajadores y clientes
- **Clientes:** se registran solos con el mismo botón y solo ven el catálogo.
- **Trabajadores:** se registran igual. Luego tú entras a **Configuración → Usuarios → Editar** y les das su rol (vendedor, almacén, cajero o administrador).

## Cosas que debes saber
- Los datos del negocio se guardan completos en un solo registro. Si dos trabajadores guardan casi al mismo tiempo, el segundo recibe un aviso, se cargan los cambios del primero y debe repetir su última acción.
- Los clientes nunca reciben costos, ventas ni caja: solo ven el catálogo (foto, raza, peso, precio de referencia).
- Los proyectos gratis de Supabase se pausan si pasan unos 7 días sin uso; se reactivan con un clic en su panel.
- Haz respaldos de vez en cuando en Configuración → Respaldo.
- Esta versión no pude probarla contra un servidor real. Si algo falla en el paso 4 o 5, dime el mensaje exacto y lo corrijo.
