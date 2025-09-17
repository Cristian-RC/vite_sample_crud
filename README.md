# Simple CRUD

This project is for testing my skills that show it a simple CRUD with authentication

### Layout
```bash
fullstack-vite-fastapi-sqlmodel/
├─ backend/
│  ├─ app/
│  │  ├─ core/        # config y seguridad
│  │  ├─ db/          # engine y sesión
│  │  ├─ models/      # SQLModel (User, Contact)
│  │  ├─ routers/     # auth, contacts
│  │  └─ main.py
│  └─ requirements.txt
└─ frontend/
   ├─ index.html
   └─ src/
      ├─ lib/         # axios client, queryClient
      ├─ auth/        # context + guard
      ├─ pages/       # Login, Contacts
      ├─ components/  # FormContact, DataTable
      └─ main.tsx

```