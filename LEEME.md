# Aroma Cuentas

## 1. Subirla a GitHub Pages

1. Crea un repositorio público nuevo, por ejemplo `aroma-cuentas`. Solo lleva el código; las ventas no se suben ahí.
2. Sube todos los archivos de esta carpeta a la raíz del repositorio.
3. En **Settings > Pages**, elige la rama `main` y la carpeta `/ (root)`, y guarda.
4. GitHub te da un enlace como `https://tu-usuario.github.io/aroma-cuentas/`.

## 2. Ponerla en el iPhone

1. Abre el enlace en Safari.
2. Toca **Compartir > Agregar a pantalla de inicio**.
3. Ábrela una vez desde el ícono con internet. Después abre también sin conexión.

Usa siempre el ícono: Safari y la app instalada guardan sus datos por separado.

## 3. Compartir los datos entre los tres (Supabase)

1. Crea un proyecto en supabase.com.
2. En **SQL Editor**, pega y ejecuta esto:

```sql
create table public.registros (
  id uuid primary key,
  tipo text not null check (tipo in ('producto','entrada','venta','abono')),
  datos jsonb not null,
  borrado boolean not null default false,
  actualizado timestamptz not null default now()
);
create index on public.registros (actualizado, id);

create function public.marcar_actualizado() returns trigger
language plpgsql set search_path = '' as $$
begin
  new.actualizado := pg_catalog.clock_timestamp();
  return new;
end $$;

create trigger registros_actualizado before insert or update on public.registros
for each row execute function public.marcar_actualizado();

alter table public.registros enable row level security;
revoke all on public.registros from anon;
grant select, insert, update on public.registros to authenticated;
create policy "ver" on public.registros for select to authenticated using (true);
create policy "agregar" on public.registros for insert to authenticated with check (true);
create policy "cambiar" on public.registros for update to authenticated using (true) with check (true);
```

3. **Importante:** en **Authentication > Sign In / Providers**, apaga **Allow new users to sign up**. Cualquiera con una cuenta en el proyecto puede ver y cambiar los datos.
4. En **Authentication > Users**, crea un usuario con correo y contraseña para cada uno de los tres.
5. Copia la URL del proyecto y la clave pública (`anon` o `publishable`). Nunca uses la clave `service_role` o `secret`.
6. En cada iPhone, abre **Ajustes** en la app, pon esos datos y toca **Conectar**.

Si dos personas cambian el mismo registro sin internet, queda el último que se sincronice. Las ventas y los abonos nuevos no se pisan.

En el plan gratis, Supabase pausa el proyecto si casi no se usa durante una semana. Se reactiva desde su panel con **Resume project**; mientras tanto la app sigue anotando en cada teléfono.

## Copias

En **Ajustes > Guardar copia** sale un archivo con todo. Mientras no conectes Supabase, haz copias seguido: los datos están solo en ese teléfono.
