# Shine Club booking setup

## 1. Configure Supabase

Create a Supabase project and open its SQL Editor. Run this once to create the bookings table and access policies:

```sql
create table if not exists public.bookings (
  id uuid primary key default gen_random_uuid(),
  booking_ref text not null unique,
  customer_name text not null check (char_length(btrim(customer_name)) between 2 and 100),
  phone text not null check (phone ~ '^\+256[0-9]{9}$'),
  car_plate text not null check (car_plate ~ '^[A-Z]{2,3} ?[0-9]{3,4}[A-Z]$'),
  service text not null,
  service_price integer not null check (
    (service = 'Full Body + Engine Wash' and service_price = 25000) or
    (service = 'Executive Clean' and service_price = 45000) or
    (service = 'Full Detail' and service_price = 120000)
  ),
  service_duration text not null,
  location text not null check (location in ('Kololo', 'Ntinda', 'Bugolobi', 'Makindye')),
  booking_date date not null,
  time_slot text not null check (time_slot in ('9:00 AM', '10:30 AM', '12:00 PM', '2:00 PM', '3:30 PM')),
  vehicle text not null check (vehicle in ('Saloon', 'SUV / 4x4', 'Pickup', 'Van')),
  alert_methods text[] not null check (
    cardinality(alert_methods) > 0 and alert_methods <@ array['WhatsApp', 'SMS']::text[]
  ),
  deposit_amount integer not null check (deposit_amount = 5000),
  status text not null default 'booked' check (status in ('booked', 'in_progress', 'ready', 'cancelled')),
  created_at timestamptz not null default now()
);

alter table public.bookings enable row level security;
revoke all on public.bookings from anon, authenticated;
grant insert on public.bookings to anon;
grant select on public.bookings to authenticated;
grant update (status) on public.bookings to authenticated;

drop policy if exists "Public can create validated bookings" on public.bookings;
create policy "Public can create validated bookings"
  on public.bookings for insert to anon
  with check (true);

drop policy if exists "Attendants can view bookings" on public.bookings;
create policy "Attendants can view bookings"
  on public.bookings for select to authenticated
  using ((auth.jwt() -> 'app_metadata' ->> 'role') = 'attendant');

drop policy if exists "Attendants can mark bookings ready" on public.bookings;
create policy "Attendants can mark bookings ready"
  on public.bookings for update to authenticated
  using ((auth.jwt() -> 'app_metadata' ->> 'role') = 'attendant')
  with check (
    (auth.jwt() -> 'app_metadata' ->> 'role') = 'attendant'
    and status = 'ready'
  );
```

Only give staff the `attendant` role through trusted Supabase admin tooling. Create attendant accounts in Supabase Auth and set `app_metadata.role` to `attendant` using trusted admin tooling. Do not put a service-role key in the website.

In Supabase project settings, copy the **Project URL** and the **anon/public key**. Put them into `config.js`, along with the manager's WhatsApp number in international format using digits only (for Uganda, start with `256`; omit `+` and spaces):

```js
window.SHINECLUB_CONFIG = {
  supabaseUrl: "https://your-project.supabase.co",
  supabaseAnonKey: "your-supabase-anon-key",
  managerWhatsApp: "2567XXXXXXXX"
};
```

The public key is intended for browser use; row-level security and database constraints protect the table. Never use the `service_role` key here.

## 2. Attendant page

Attendants sign in at `admin.html` with their Supabase Auth email and password. The page lists today's bookings, refreshes every 30 seconds, and can mark a booking `ready`. That update is limited to the status column by the policy above. After the update succeeds, WhatsApp opens with a ready-for-pickup message addressed to the customer's saved phone number; the attendant must tap **Send**. If the browser blocks the automatic tab, use the **Open WhatsApp message** link on the booking.

The page is not linked from the public booking page and is marked `noindex`, but its URL is not a security control. Authentication and the database row-level security policies enforce access.

## 3. Run the website

Serve this folder with a static web server or deploy it to a static host. Open `index.html`, submit a test booking, then confirm the record appears in Supabase under **Table Editor → bookings**. The submit action saves the row first, then opens a WhatsApp draft addressed to the configured manager. The customer must tap **Send** in WhatsApp; the website cannot send a WhatsApp message on their behalf.

Ready-alert preferences are saved with each booking. Automatic SMS/WhatsApp notifications, online deposit collection, slot availability enforcement, and real-time booking updates need separate integrations and are not enabled.
