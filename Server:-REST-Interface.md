# REST Interface of Server

Method Type | URI | Header | Input | Output
--- | --- | --- | --- | ---
POST | "/api/auth/register" | none | ```{ "email": "string (email format)", "password": "string", "firstname": "string", "lastname": "string"}``` | (200) ```{ "data": "string" }```; (400) string
POST | "api/auth/login" | none | ```{ "email": "string (email format)",	"password": "password" }``` | (200) ```{"email":"string","sessionid":"string"}```; (400) string
POST | "api/auth/logout" | AUTHORIZATION = "token" | none | (200) ``` { "data": "string" } ```; (403) if not authenticated