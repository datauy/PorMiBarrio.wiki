API (servicios de PMB)

**Servicio para obtener usuarios de la aplicación:**

URL: /api/get_users

Parámetros: 
- user: string
- password: string
- body_id: integer (admin)
- problem_state: string (si vacío entónces todos)
- areas: string
- category: string
- last_report: date (chequea contra el último reporte)
- last_update: date (chequea contra el último comment)
- user_min_problems_count: integer (=0 sólo admin si problem_state=null)

Retorna:
- result: integer (0,1)
- message: string (muestra error en caso de result=0)
- user -> email
       -> name
       -> id


