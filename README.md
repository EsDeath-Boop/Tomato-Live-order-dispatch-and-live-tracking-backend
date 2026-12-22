# Tomato-Live-order-dispatch-and-live-tracking-backend

Initial Architecture
                  ┌─────────────────────────┐
                  │        CLIENTS          │
                  │                         │
                  │ Customer / Restaurant   │
                  │ Rider / Admin           │
                  └────────────┬────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │      GO API SERVER      │
                  │                         │
                  │ Chi HTTP Router         │
                  │ JWT Authentication      │
                  │ Role-Based Access       │
                  │ Request Validation      │
                  └────────────┬────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
       ┌────────────┐   ┌────────────┐   ┌────────────┐
       │   ORDER    │   │   RIDER    │   │  PAYMENT   │
       │  SERVICE   │   │  SERVICE   │   │  SERVICE   │
       └─────┬──────┘   └─────┬──────┘   └─────┬──────┘
             │                │                │
             └────────────────┼────────────────┘
                              │
                              ▼
                  ┌─────────────────────────┐
                  │    DATA & MESSAGING     │
                  │                         │
                  │ PostgreSQL              │
                  │ Redis                   │
                  └────────────┬────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │    ASYNC WORKER         │
                  │                         │
                  │ Dispatch Jobs           │
                  │ Rider Matching          │
                  │ Offer Expiration        │
                  │ Retry Mechanism         │
                  └────────────┬────────────┘
                               │
                    ┌──────────┴──────────┐
                    ▼                     ▼
             ┌────────────┐       ┌────────────┐
             │ REALTIME   │       │ AI SUPPORT │
             │ SSE        │       │ SERVICE    │
             └────────────┘       └────────────┘
