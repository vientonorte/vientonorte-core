# Cadencias Buffer VN

Este archivo describe ritmos de trabajo. No instala cron ni launchd. Los agentes locales no crean cron.

## Frecuencias

### Prospección semanal (turno PM del sprint)
- **Día:** Domingo (inicio sprint VN)
- **Hora:** 15:00 - 17:00 (2 horas)
- **Output:** `fichas/`, `borradores.md`, `leads.csv`

### Posts semanales (LinkedIn)
- **Frecuencia:** 1 post por semana
- **Día:** Martes 10:00 AM (franja estándar)
- **Input:** Láminas de Figma + posts pasados del vault

### Newsletter mensual
- **Frecuencia:** 1 newsletter por mes
- **Día:** Último viernes del mes, 16:00
- **Cubre:** SEM/news-covers (vault)

## Flujo de ejecución

### 1. Prospección
Señales B → Señales rubro (Google Maps API) → Auditoría → Puntaje → Clasificar → Plantilla → QA humano

### 2. Generación de posts
Leer posts pasados → Extraer patrones → Usar Figma como referencia → Generar copy → QA humano

### 3. Publicación (requiere OK explícito)
Borradores aprobados → Crear en Buffer → Programar según Calendar

## Gates de seguridad

- **Sin envío sin OK explícito del usuario**
- **Solo datos públicos** (sin RUT, teléfonos, correos personales)
- **Ningún scraping de Google/Maps sin API oficial**
- **Links solo `https://vientonorte.io/servicios/` con UTM correcta**
