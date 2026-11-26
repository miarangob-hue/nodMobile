# Especificación Técnica Mobile: Pet Dating (Conecta Mascotas) y Control Dinámico de Servicios

**Versión:** 2.0.0  
**Fecha:** 26 de Noviembre de 2026  
**Audiencia:** Desarrolladores y Agente de Desarrollo de `nodMobile`  
**Proyectos Backend Relacionados:** Nod Customer (`nod-api`), Nod Pets Admin, Nod Pets Provider  

---

## 1. Resumen Ejecutivo y Arquitectura

El módulo **Pet Dating** ("Conecta Mascotas" / "Pet Matches") permite a los tutores de mascotas encontrar compañeros de paseo, juego o socialización para sus perros y gatos mediante un feed de descubrimiento por compatibilidad, swipes y chat privado una vez que existe interés mutuo (*match*).

### Reglas Clave de Seguridad y Privacidad
1. **Autenticación Estándar:** Cada llamada requiere el header `Authorization: Bearer <JWT_Customer>`. La identidad del usuario siempre se deriva del claim `sub` del token. Nunca se confía en un `customer_id` enviado por parámetro.
2. **Privacidad de Ubicación:** La ubicación del usuario solo se almacena en su propio perfil. Al consultar candidatos ajenos en el feed, las coordenadas geográficas (`latitude`, `longitude`) son automáticamente **ofuscadas en servidor a ~1 km de precisión** para proteger la dirección exacta del hogar.
3. **Requisito Bloqueante para Descubrimiento:** Para que una mascota aparezca en el feed de otros usuarios o pueda consultar candidatos, **debe tener un perfil social creado (`discovery_enabled: true`) y al menos una foto marcada como principal (`is_primary: true`)**. Si no cuenta con esto, la API retorna `404` con mensaje `Create the social profile for this pet before discovering candidates`.

---

## 2. Ciclo de Vida del Pet Dating

```text
[ 1. Crear/Actualizar Perfil Social ] 
       │   (bio, temperamento, energía, vacunas, ubicación)
       ▼
[ 2. Subir Fotos y Marcar Principal ]
       │   (hasta 6 fotos; obligatorio marcar 1 is_primary)
       ▼
[ 3. Configurar Preferencias de Búsqueda ]
       │   (distancia máx km, edades, sexo, tamaños, vacunas)
       ▼
[ 4. Consultar Feed de Candidatos ] ◄── Filtra bloqueados/swipes previos
       │   (GET /discovery/candidates con score de compatibilidad)
       ▼
[ 5. Swipes (Like / Pass / Super Like) ]
       │   (POST /discovery/swipes - Rate limit: 60/min, 500/día)
       ├─────────────────────────┐
       ▼ (Si hay interés mutuo)   ▼ (Si no hay match)
[ 6. ¡Es un Match! 🐾 ]         [ Continúa Descubriendo ]
       │   (Crea registro en pet_matches y notifica a ambos tutores)
       ▼
[ 7. Chat Privado en Tiempo Real ]
       │   (Mensajes entre tutores con confirmación de lectura e idempotencia)
       ▼
[ 8. Herramientas de Seguridad ]
       (Bloquear mascota / Reportar perfil)
```

---

## 3. Especificación Exhaustiva de Endpoints

**URL Base de nod-api:**
* Staging / Lovable Cloud: `https://erssscbpzsosmvpusnru.supabase.co/functions/v1/nod-api`
* Producción: `https://api.nodnova.com/v1` (o proxy del entorno)

Headers obligatorios en todas las peticiones:
```http
Authorization: Bearer <JWT_SESION_CLIENTE>
x-api-key: <NOD_CUSTOMER_API_KEY>
Content-Type: application/json
```

---

### 3.1 Perfil Social de la Mascota

#### `GET /pets/{pet_id}/social-profile`
Obtiene la ficha social de la mascota. Si es consultada por su propio dueño (`self`), devuelve coordenadas reales; si es consultada por un tercero, devuelve coordenadas redondeadas a ~1 km.

* **Parámetros URL:** `pet_id` (UUID).
* **Query Params opcionales:** `customer_id` (para retrocompatibilidad).
* **Respuesta Exitosa (200 OK):**
```json
{
  "profile": {
    "pet_id": "8fa3c004-9a4d-4b8c-b631-5079a4de5b99",
    "display_name": "Rocky",
    "bio": "Amigable, enérgico y adora correr en el parque.",
    "species": "dog",
    "breed": "Golden Retriever",
    "sex": "male",
    "birth_date": "2024-03-15",
    "age_months": 32,
    "size": "large",
    "energy_level": "high",
    "temperament_tags": ["sociable", "jugueton", "obediente"],
    "looking_for": ["play", "walks"],
    "vaccinated": true,
    "sterilized": true,
    "primary_photo_url": "https://storage.nodnova.com/.../rocky-main.jpg",
    "photos": [
      {
        "id": "photo-uuid-1",
        "url": "https://storage.nodnova.com/.../rocky-main.jpg",
        "position": 1,
        "is_primary": true
      }
    ],
    "location": {
      "latitude": -33.4152,
      "longitude": -70.6071,
      "comuna": "Las Condes"
    },
    "discovery_enabled": true
  }
}
```

---

#### `PUT /pets/{pet_id}/social-profile`
Crea o actualiza los datos sociales de la mascota.

* **Parámetros URL:** `pet_id` (UUID).
* **Request Body:**
```json
{
  "bio": "Le encanta jugar con la pelota y convive excelente con otros perros.",
  "sex": "male",
  "birth_date": "2024-03-15",
  "energy_level": "high",
  "looking_for": ["play", "walks"],
  "temperament_tags": ["sociable", "activo", "amigable"],
  "vaccinated": true,
  "sterilized": true,
  "latitude": -33.415234,
  "longitude": -70.607123,
  "comuna": "Las Condes",
  "discovery_enabled": true
}
```
* **Valores Permitidos:**
  * `sex`: `"male"`, `"female"`, `"unknown"`
  * `energy_level`: `"low"`, `"medium"`, `"high"`
  * `looking_for`: strings (máx 12 elementos, ej: `["play", "walks", "friendship"]`)
  * `temperament_tags`: strings (máx 12 elementos)
* **Respuesta Exitosa (200 OK):** Devuelve el objeto `profile` actualizado.

---

### 3.2 Gestión de Fotos Sociales

#### `POST /pets/{pet_id}/social-profile/photos`
Sube una foto al perfil social (máximo 6 fotos por mascota). Si es la primera foto que se sube, automáticamente se marca como `is_primary: true`.

* **Formato 1: Multipart Form Data (Recomendado para Mobile):**
  * `file`: Archivo binario (JPEG/PNG/WEBP/HEIC, máx 5MB).
  * `position`: Entero (1 a 6).
  * `is_primary`: Booleano opcional (`"true"` / `"false"`).
* **Formato 2: JSON con Base64:**
```json
{
  "photo_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
  "position": 1,
  "is_primary": true
}
```
* **Respuesta Exitosa (201 Created):**
```json
{
  "photo": {
    "id": "photo-uuid-1",
    "position": 1,
    "url": "https://storage.nodnova.com/pet-social-photos/...jpg",
    "is_primary": true
  }
}
```

#### `DELETE /pets/{pet_id}/social-profile/photos/{photo_id}`
Elimina una foto del perfil social y de Cloud Storage. Si la foto eliminada era la principal, el backend promueve automáticamente la siguiente foto disponible.

#### `PUT /pets/{pet_id}/social-profile/photos/{photo_id}/primary`
Establece una foto existente como la principal (`is_primary: true`).

---

### 3.3 Preferencias de Descubrimiento

#### `GET /pets/{pet_id}/discovery-preferences`
Consulta los filtros con los que la mascota buscará candidatos en el feed.

#### `PUT /pets/{pet_id}/discovery-preferences`
Guarda las preferencias de filtrado.

* **Request Body:**
```json
{
  "max_distance_km": 15,
  "species": ["dog"],
  "sex": ["male", "female"],
  "min_age_months": 6,
  "max_age_months": 120,
  "sizes": ["small", "medium", "large"],
  "looking_for": ["play", "walks"],
  "required_vaccinated": true
}
```
* **Respuesta Exitosa (200 OK):**
```json
{
  "preferences": {
    "pet_id": "pet-uuid",
    "max_distance_km": 15,
    "species": ["dog"],
    "sex": ["male", "female"],
    "min_age_months": 6,
    "max_age_months": 120,
    "sizes": ["small", "medium", "large"],
    "looking_for": ["play", "walks"],
    "required_vaccinated": true
  }
}
```

---

### 3.4 Feed de Descubrimiento de Candidatos

#### `GET /discovery/candidates`
Devuelve la lista ordenada de mascotas compatibles según las preferencias del tutor y el algoritmo de matching.

* **Query Parameters:**
  * `pet_id` (Obligatorio): UUID de mi mascota activa que está buscando.
  * `limit` (Opcional): Cantidad por página (por defecto 20, máx 30).
  * `cursor` (Opcional): Cursor codificado para paginación infinita.
* **Filtros automáticos en backend:**
  * Excluye mascotas propias del usuario.
  * Excluye mascotas ya evaluadas con swipe previo (like, pass o super_like).
  * Excluye mascotas bloqueadas o reportadas por el usuario.
  * Excluye mascotas sin foto principal.
  * Filtra por distancia geográfica máxima (`max_distance_km`).
* **Respuesta Exitosa (200 OK):**
```json
{
  "items": [
    {
      "pet_id": "target-pet-uuid-1",
      "display_name": "Luna",
      "age_months": 24,
      "species": "dog",
      "breed": "Border Collie",
      "sex": "female",
      "size": "medium",
      "bio": "Súper activa, le encanta buscar el frisbee.",
      "distance_km": 4.5,
      "comuna": "Providencia",
      "temperament_tags": ["jugueton", "inteligente", "sociable"],
      "looking_for": ["play", "walks"],
      "compatibility_score": 92,
      "primary_photo_url": "https://storage.nodnova.com/.../luna-1.jpg",
      "photos": [
        "https://storage.nodnova.com/.../luna-1.jpg",
        "https://storage.nodnova.com/.../luna-2.jpg"
      ]
    }
  ],
  "next_cursor": "eyJvZmZzZXQiOjIwfQ=="
}
```

---

### 3.5 Swipes y Emparejamientos (Matches)

#### `POST /discovery/swipes`
Registra la interacción del tutor con un candidato.

* **Request Body:**
```json
{
  "actor_pet_id": "mi-mascota-uuid",
  "target_pet_id": "mascota-candidata-uuid",
  "decision": "like"
}
```
* **Valores de `decision`:** `"like"`, `"pass"`, `"super_like"`.
* **Rate Limits de Protección:** Máximo 60 swipes por minuto y 500 por día (retorna `429 rate_limited` si se excede).
* **Respuesta Exitosa (201 Created):**
  * **Caso 1: Hay Match Mutuo:**
    ```json
    {
      "matched": true,
      "match": {
        "id": "match-uuid-123",
        "pet_ids": ["mi-mascota-uuid", "mascota-candidata-uuid"],
        "status": "active",
        "created_at": "2026-11-26T20:30:00Z"
      }
    }
    ```
    *El backend envía automáticamente una notificación push a ambos tutores: `"¡Nuevo match! 🐾" y activa el canal de chat.*
  * **Caso 2: Aún no hay Match (o fue `pass`):**
    ```json
    {
      "matched": false,
      "match": null
    }
    ```

#### `POST /discovery/swipes/undo`
Deshace el último swipe sobre una mascota. Si había generado un match activo, cierra el match de forma atómica.
* **Request Body:** `{ "actor_pet_id": "uuid", "target_pet_id": "uuid" }`
* **Respuesta:** `{ "ok": true }`

---

### 3.6 Gestión de Matches y Chat

#### `GET /matches`
Lista los matches activos del usuario (o de una mascota específica).
* **Query Params:**
  * `pet_id` (Opcional): Filtra matches de una de mis mascotas.
  * `limit` (Opcional, máx 50).
  * `cursor` (Opcional).
* **Respuesta Exitosa (200 OK):**
```json
{
  "items": [
    {
      "id": "match-uuid-123",
      "pet_ids": ["mi-mascota-uuid", "target-pet-uuid"],
      "pet": {
        "id": "target-pet-uuid",
        "display_name": "Luna",
        "photo_url": "https://storage.nodnova.com/.../luna-1.jpg"
      },
      "my_pet_id": "mi-mascota-uuid",
      "last_message": {
        "id": "msg-uuid-1",
        "text": "¡Hola! ¿Vamos a pasear al parque este sábado?",
        "created_at": "2026-11-26T20:35:00Z"
      },
      "unread_count": 1,
      "status": "active",
      "created_at": "2026-11-26T20:30:00Z"
    }
  ],
  "next_cursor": null
}
```

#### `DELETE /matches/{match_id}`
Deshace el match (*Unmatch*). Cierra la conversación de forma definitiva para ambas partes (`status: "closed"`).

#### `GET /matches/{match_id}/messages`
Obtiene el historial de chat con el tutor de la otra mascota.
* **Query Params:** `limit` (máx 50), `cursor`.
* **Respuesta:**
```json
{
  "items": [
    {
      "id": "msg-uuid-1",
      "match_id": "match-uuid-123",
      "sender_customer_id": "user-uuid-abc",
      "text": "¡Hola! ¿Vamos a pasear al parque este sábado?",
      "created_at": "2026-11-26T20:35:00Z",
      "read_at": "2026-11-26T20:36:10Z"
    }
  ],
  "next_cursor": null
}
```

#### `POST /matches/{match_id}/messages`
Envía un mensaje en el chat del match.
* **Request Body:**
```json
{
  "text": "¡Claro! Nos vemos a las 11:00 en la plaza.",
  "client_message_id": "uuid-v4-generado-por-mobile-para-evitar-duplicados"
}
```

#### `POST /matches/{match_id}/messages/read`
Marca los mensajes como leídos para actualizar el contador de no leídos.
* **Request Body:** `{ "last_read_message_id": "msg-uuid-1" }`
* **Respuesta:** `{ "ok": true }`

---

### 3.7 Seguridad: Bloqueos y Reportes

* `POST /discovery/blocks`: Bloquea una mascota. Payload: `{ "actor_pet_id": "uuid", "target_pet_id": "uuid" }`. Ambas mascotas desaparecen mutuamente del feed y cualquier match existente se cierra.
* `GET /discovery/blocks?actor_pet_id={pet_id}`: Lista las mascotas bloqueadas.
* `DELETE /discovery/blocks/{target_pet_id}?actor_pet_id={actor_pet_id}`: Desbloquea a la mascota.
* `POST /discovery/reports`: Reporta un perfil por motivos de seguridad.
  * Motivos válidos (`reason`): `"fake_profile"`, `"inappropriate_content"`, `"harassment"`, `"animal_welfare"`, `"scam"`, `"other"`.

---

## 4. Control Dinámico de Servicios y Funcionalidades (Feature Toggles)

Para que el Administrador de NOD pueda **encender o apagar servicios o funcionalidades en tiempo real**, y que la aplicación móvil **solo muestre los elementos activos sin necesidad de recompilar ni subir una nueva versión a Google Play o App Store**, se implementa una arquitectura basada en dos niveles:

```text
[ Panel de Administración NOD (Nod Pets Admin) ]
                      │
   ┌──────────────────┴──────────────────┐
   ▼                                     ▼
Switch por Familia de Servicios       Switch por Servicio Individual / Feature
(ej. "Mascotas", "Hogar")             (ej. "Dating", "Paseos", "Hospedaje")
   │                                     │
   └──────────────────┬──────────────────┘
                      ▼
       [ API de Catálogo & Configuración ]
          • GET /get-families-with-services
          • GET /app/config
                      │
                      ▼
[ Aplicación Mobile (nodMobile) ]
Renderizado condicional reactivo de Tabs, Menús y Pantallas
```

### 4.1 Nivel 1: Catálogo Dinámico de Servicios (Ya Operativo en Admin)

El backend de administración ya cuenta con las tablas `service_families` y `services` con las columnas `is_active` e `is_visible`.

Al invocar la API del catálogo desde Mobile:
`GET {ADMIN_API}/get-families-with-services` (con `x-api-key: NOD_ADMIN_API_KEY`)

La respuesta **solo incluye las familias y servicios que estén marcados como activos (`is_active: true`) y visibles (`is_visible: true`)**:

```json
{
  "families": [
    {
      "id": "fam-uuid-1",
      "name": "Mascotas",
      "description": "Servicios para el cuidado de mascotas",
      "services": [
        {
          "id": "svc-uuid-1",
          "name": "Paseos",
          "icon": "dog",
          "description": "Paseos caninos programados",
          "flag_domicilio": true,
          "flag_presencial": true
        },
        {
          "id": "svc-uuid-2",
          "name": "Hospedaje",
          "icon": "home",
          "description": "Cuidado nocturno en casa del cuidador",
          "flag_domicilio": false,
          "flag_presencial": true
        },
        {
          "id": "svc-uuid-3",
          "name": "Conecta Mascotas (Dating)",
          "icon": "heart",
          "description": "Socialización y emparejamiento entre mascotas",
          "flag_domicilio": false,
          "flag_presencial": true
        }
      ]
    },
    {
      "id": "fam-uuid-2",
      "name": "Hogar",
      "description": "Servicios profesionales para el hogar",
      "services": [
        {
          "id": "svc-uuid-4",
          "name": "Gasfitería",
          "icon": "tool",
          "description": "Reparaciones e instalaciones de gas y agua"
        }
      ]
    }
  ]
}
```

* **Si el administrador apaga "Hogar" en Admin:** La familia `"Hogar"` desaparece de la lista `families`. La app móvil oculta automáticamente el selector de Hogar en el banner superior y en el bottom navigation.
* **Si el administrador apaga "Conecta Mascotas (Dating)":** El servicio desaparece del array `services`. La app móvil oculta el botón de acción rápida y el tab de Matches.

---

### 4.2 Nivel 2: Endpoint Unificado de Configuración Móvil (`GET /app/config`)

Para control directo de módulos globales que van más allá del catálogo de servicios (por ejemplo: habilitar pagos, SOS, Comunidad o Dating), se expone el endpoint:

#### `GET /app/config`
* **Acceso:** Público / Autenticado (con `x-api-key`).
* **Respuesta:**
```json
{
  "app_version_min": "1.0.32",
  "maintenance_mode": false,
  "features": {
    "pet_dating": true,
    "community_feed": true,
    "home_services": true,
    "mercadopago_payments": true,
    "credits_wallet": true,
    "sos_emergency": true
  },
  "modules": [
    {
      "key": "pet_dating",
      "label": "Conecta Mascotas",
      "enabled": true,
      "route": "dog_match",
      "icon": "heart"
    },
    {
      "key": "home_services",
      "label": "NOD Home",
      "enabled": true,
      "route": "home_services",
      "icon": "home"
    },
    {
      "key": "community",
      "label": "Comunidad",
      "enabled": true,
      "route": "community",
      "icon": "users"
    }
  ]
}
```

---

## 5. Guía de Implementación en `nodMobile`

### 5.1 Enrutamiento y Tabs Dinámicos en `CustomerAppScreen.tsx`

Actualmente en `CustomerAppScreen.tsx`, los botones inferiores y las vistas están definidos de forma estática:
```typescript
// ANTES (Estático):
const bottomItems = [
  ["home_services", "home", "Inicio", "home"],
  ["dog_match", "heart", "Matches", "dog_match"]
];
```

**Implementación Recomendada (Dinámica):**
1. Al cargar la app en el splash/login, realizar una llamada a `GET /app/config` y `getServiceOptions()`.
2. Guardar en el estado global (o React Context) las flags activas (`activeFeatures`).
3. Construir la barra inferior (`bottomItems`) filtrando por las funcionalidades habilitadas:

```typescript
// DESPUÉS (Dinámico):
const bottomItems = useMemo(() => {
  const items: BottomNavigationItem[] = [
    ["home_services", "home", "Inicio", "home"]
  ];

  if (features.pet_dating) {
    items.push(["dog_match", "heart", "Matches", "dog_match"]);
  }

  if (features.community_feed) {
    items.push(["community", "users", "Comunidad", "community"]);
  }

  return items;
}, [features]);
```

### 5.2 Manejo de Fallback y Mascotas sin Perfil Social
En la pantalla `DogMatchView` de `CustomerAppScreen.tsx`:
* **Paso previo:** Verificar si la mascota seleccionada (`selectedPet`) tiene perfil social y foto.
* Si el backend responde `404` con `Create the social profile...`:
  * **No** cargar candidatos demo fijados.
  * Mostrar una vista amigable de activación: *"¡Activa a [Nombre Mascota] en Conecta Mascotas! Sube una foto y cuéntanos su personalidad para empezar a buscar amigos."* con un botón que abra el formulario de perfil social (`PUT /pets/{id}/social-profile`).
* Una vez guardado el perfil con foto principal, recargar `getDiscoveryCandidates` para mostrar los perfiles reales.

---

## 6. Checklist de Certificación para Mobile

- [ ] **Configuración Dinámica:** La app consulta `GET /app/config` y `getServiceOptions()` al iniciar y ajusta dinámicamente sus pestañas.
- [ ] **Apagado en Caliente:** Si el administrador apaga `pet_dating` en el backend, la pestaña de Matches y los accesos directos desaparecen de la app móvil inmediatamente tras reiniciar o refrescar.
- [ ] **Onboarding Social de Mascota:** El usuario puede completar la bio, vacunas, energía y temperamento de su mascota desde mobile.
- [ ] **Subida de Fotos:** El usuario puede seleccionar y subir fotos desde la galería, y marcar cuál es la principal (`is_primary`).
- [ ] **Feed Real:** `GET /discovery/candidates` muestra candidatos reales con distancia aproximada y compatibilidad (score).
- [ ] **Swipe y Match:** Al dar like sobre un candidato con like previo, se despliega la alerta animada *"¡Es un match! 🐾"*, creando el canal en la pestaña Matches.
- [ ] **Chat:** El tutor puede enviar y recibir mensajes dentro del match, con confirmación de lectura y protección de identidad por token JWT.
- [ ] **Seguridad:** Los botones de "Bloquear" y "Reportar" funcionan contra la API y ocultan inmediatamente al candidato de ambos feeds.
