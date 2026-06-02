.
├── index.html            # Header intruso eliminado; aria-errormessage en form
├── style.css             # Sin !important; Modern CSS Reset; container queries
└── js/
    ├── main.js                       # Composition root + cleanup global (pagehide)
    ├── config.js                     # Configuración inmutable (Object.freeze profundo)
    ├── services/
    │   ├── ScheduleService.js        # Lógica pura de horarios (testeable)
    │   └── WhatsAppService.js        # Construcción de URLs wa.me
    └── modules/
        ├── MobileNav.js              # Nav accesible con cleanup
        ├── ScheduleBadge.js          # Render del badge abierto/cerrado
        ├── FormValidator.js          # FormData + aria-invalid/aria-errormessage
        ├── BookingForm.js            # Orquesta validator + WhatsApp
        └── RevealObserver.js         # IntersectionObserver centralizado + destroy()
