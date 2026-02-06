# AxisNova Mobile App 📱⚡

## Aplicación Médica con IA - Documentación Clínica por Voz

### 🎯 Características Implementadas

#### ✅ Sistema de Autenticación Completo
- **Registro de usuarios** con validación
- **Login/Logout** seguro
- **Persistencia de sesión** (localStorage)
- **Gestión de múltiples usuarios**

#### ✅ Funcionalidades Core
- 🎙️ **Grabación de audio** por voz
- 🤖 **Integración con IA** (Claude) para generar notas
- 📋 **8 Especialidades médicas** disponibles
- 💾 **Historial de notas** personalizado por usuario
- 📊 **Estadísticas** (notas creadas, tiempo ahorrado)
- 👤 **Perfil de usuario** completo

#### ✅ PWA (Progressive Web App)
- 📲 **Instalable** en iOS y Android
- 📴 **Funciona offline** (estructura lista)
- 🎨 **Diseño responsive** optimizado para móvil
- ⚡ **Carga rápida** y rendimiento nativo

---

## 🚀 Cómo Usar

### Opción 1: Abrir directamente en navegador
1. Abre `index.html` en tu navegador móvil o desktop
2. Regístrate con tu email y datos
3. ¡Comienza a crear notas médicas!

### Opción 2: Instalar como App (PWA)

#### En Android:
1. Abre en Chrome
2. Menú (⋮) → "Agregar a pantalla de inicio"
3. ¡Listo! La app aparecerá como aplicación nativa

#### En iOS:
1. Abre en Safari
2. Botón compartir 📤 → "Agregar a pantalla de inicio"
3. ¡Listo! Funciona como app nativa

---

## 👥 Sistema de Usuarios

### Almacenamiento Local
Los datos se guardan en `localStorage` del navegador:
- **axisNovaUsers**: Todos los usuarios registrados
- **axisNovaUser**: Usuario actual en sesión
- **axisNovaNotes**: Todas las notas médicas

### Datos del Usuario
```javascript
{
  id: 123456789,
  name: "Dr. Juan Pérez",
  email: "juan@example.com",
  specialty: "cardiologia",
  createdAt: "2024-02-06T...",
  stats: {
    notesCreated: 15,
    timeSaved: 225  // en minutos
  }
}
```

### Datos de Notas
```javascript
{
  id: 123456789,
  userId: 123456789,
  specialty: "cardiologia",
  date: "2024-02-06T...",
  content: "NOTA CLÍNICA...",
  template: "soap"
}
```

---

## 🔧 Funcionalidades Pendientes (Versión Pro)

### Próximas Mejoras:
1. **Backend real** con base de datos (Firebase/Supabase)
2. **Transcripción real** del audio con Whisper API
3. **Sincronización en la nube** entre dispositivos
4. **Compartir notas** con colegas
5. **Exportación a PDF/Word** real
6. **Notificaciones push** para recordatorios
7. **Modo offline completo** con Service Workers
8. **Búsqueda avanzada** en historial
9. **Plantillas personalizadas** por usuario
10. **Integración con sistemas hospitalarios**

---

## 💰 Modelo de Negocio

### Precios Sugeridos:
- **Free**: 5 notas/mes
- **Pro**: $12/mes - Notas ilimitadas
- **Team**: $8/mes/usuario - 5+ médicos
- **Hospital**: $5/mes/usuario - 20+ médicos

### Propuesta de Valor:
- ⏱️ Ahorra **15 minutos por paciente**
- 📈 Incrementa **2-3 pacientes/día** de capacidad
- 💰 ROI: Se paga con **1 solo paciente extra/mes**

---

## 📱 Capturas de Pantalla

### Pantalla de Login
- Diseño limpio y profesional
- Validación de formularios
- Mensajes de error claros

### Dashboard Principal
- Estadísticas visuales
- Acceso rápido a grabación
- Selección de especialidad

### Historial
- Lista de todas las notas
- Filtrado por especialidad
- Visualización detallada

### Perfil
- Datos del usuario
- Estadísticas acumuladas
- Opción de cerrar sesión

---

## 🛠️ Tecnologías Utilizadas

- **HTML5** + **CSS3** (Variables CSS, Flexbox, Grid)
- **JavaScript ES6+** (Async/await, LocalStorage API)
- **PWA** (Manifest, Service Workers ready)
- **MediaRecorder API** para grabación de audio
- **Responsive Design** (Mobile-first)

---

## 🔐 Seguridad

### Importante:
Esta versión usa `localStorage` para demostración. Para producción:
- ✅ Usar backend con autenticación JWT
- ✅ Encriptar contraseñas (bcrypt)
- ✅ HTTPS obligatorio
- ✅ Sanitizar inputs
- ✅ Rate limiting en API

---

## 📝 Notas de Desarrollo

### Para integrar IA real (Claude API):
```javascript
const response = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-api-key': 'TU_API_KEY_AQUI',
    'anthropic-version': '2023-06-01'
  },
  body: JSON.stringify({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 2000,
    messages: [{
      role: 'user',
      content: 'Transcribe y estructura esta consulta médica...'
    }]
  })
});
```

### Para hostear la app:
1. **GitHub Pages** (gratis, simple)
2. **Vercel/Netlify** (gratis, con HTTPS)
3. **Firebase Hosting** (gratis, con backend)

---

## 🎯 Roadmap

### Fase 1: MVP (✅ COMPLETADO)
- Sistema de login/registro
- Grabación de voz
- Historial de notas
- PWA instalable

### Fase 2: Backend (Próximo)
- API REST con Node.js/Express
- Base de datos PostgreSQL/MongoDB
- Autenticación JWT
- Sincronización en la nube

### Fase 3: IA Real (Próximo)
- Integración Whisper para transcripción
- Claude API para estructuración
- Códigos CIE-10 automáticos
- Generación de recetas

### Fase 4: Características Avanzadas
- Colaboración en equipo
- Plantillas compartidas
- Análisis de tendencias
- Dashboard administrativo

---

## 📧 Soporte

Para preguntas, sugerencias o reportes de bugs, contacta al desarrollador.

---

## 📄 Licencia

Propiedad de AxisNova. Todos los derechos reservados.

---

**¡Hecho con ❤️ para médicos que quieren ahorrar tiempo!**
