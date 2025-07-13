
## Inicializar el proyecto:
```
go mod init github.com/Calevin/go_htmx_crud
```

## Agregar dependencia chi
```
go get -u github.com/go-chi/chi/v5
```

Hola mundo
```go
	// Instancia del router Chi
	r := chi.NewRouter()

	// Middleware que loguea las peticiones en la consola
	r.Use(middleware.Logger)

	// Ruta GET
	r.Get("/", func(w http.ResponseWriter, r *http.Request) {
		// String "hola mundo" como respuesta
		_, err := w.Write([]byte("hola mundo"))
		if err != nil {
			log.Printf("Error escribiendo la respuesta: %v", err)
		}
	})

	// Se inicia el servidor en el puerto 3000
	log.Println("Servidor iniciado en http://localhost:3000")
	err := http.ListenAndServe(":3000", r)
	if err != nil {
		log.Fatalf("Error al iniciar el servidor: %v", err)
	}
```

## Agregar dependencia sqlite
```
go get github.com/mattn/go-sqlite3
```
Uso basico
```go
	// Abre la conexión con la base de datos. Si el archivo no existe, lo crea.
	db, err := sql.Open("sqlite3", filepath)
	if err != nil {
		log.Fatalf("Error abriendo la base de datos: %v", err)
	}

	// Ping confirma que la conexión es válida.
	if err = db.Ping(); err != nil {
		log.Fatalf("Error conectando a la base de datos: %v", err)
	}

	log.Println("Conexión a la base de datos SQLite exitosa.")

	createTagsTableSQL := `
	CREATE TABLE IF NOT EXISTS tags (
		"id"    INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
		"nombre" TEXT NOT NULL UNIQUE,
		"color"  TEXT
	);`

	statement, err := db.Prepare(createTagsTableSQL)
	if err != nil {
		log.Fatalf("Error preparando la query de creación de tabla: %v", err)
	}
	_, err = statement.Exec()
	if err != nil {
		log.Fatalf("Error ejecutando la query de creación de tabla: %v", err)
	}

	return db
```

## Instalar sqlc
```
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```
Crear archivos ```schema y query```
```
mkdir -p sql/schema sql/queries
touch sql/schema/schema.sql
touch sql/queries/query.sql
```

Creación archivo sqlc.yaml. Este archivo le dice a sqlc dónde encontrar los archivos SQL y dónde colocar el código Go generado.
```yaml
# sqlc.yaml
version: "2"
sql:
  - engine: "sqlite"
    # Directorio con los archivos .sql que definen el esquema
    schema: "sql/schema"
    # Directorio con los archivos .sql que contienen las consultas
    queries: "sql/queries"
    gen:
      go:
        # Paquete Go que se generará
        package: "db"
        # Directorio de salida para el código Go
        out: "internal/db"
        # Habilita la generación de la interfaz Queries, útil para mocks
        emit_interface: true
        # Genera los struct tags para JSON, útil para APIs
        emit_json_tags: true
```

Ejemplo schema.sql
```sql
-- sql/schema/schema.sql

CREATE TABLE IF NOT EXISTS tags (
    "id"    INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "nombre" TEXT NOT NULL UNIQUE,
    "color"  TEXT
);

CREATE TABLE IF NOT EXISTS notes (
    "id"        INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "nombre"    TEXT NOT NULL,
    "contenido" TEXT
);

CREATE TABLE IF NOT EXISTS note_tags (
    "note_id" INTEGER NOT NULL,
    "tag_id"  INTEGER NOT NULL,
    PRIMARY KEY(note_id, tag_id),
    FOREIGN KEY(note_id) REFERENCES notes(id) ON DELETE CASCADE,
    FOREIGN KEY(tag_id) REFERENCES tags(id) ON DELETE CASCADE
);
```

Ejemplo query.sql
```sql
-- sql/queries/query.sql

-- name: CreateTag :one
INSERT INTO tags (nombre, color)
VALUES (?, ?)
RETURNING *;

-- name: GetTag :one
SELECT * FROM tags
WHERE id = ? LIMIT 1;

-- name: ListTags :many
SELECT * FROM tags
ORDER BY nombre;

-- name: CreateNote :one
INSERT INTO notes (nombre, contenido)
VALUES (?, ?)
RETURNING *;

-- name: ListNotes :many
SELECT * FROM notes
ORDER BY id DESC;

-- name: GetNote :one
SELECT * FROM notes
WHERE id = ? LIMIT 1;

-- name: UpdateNote :exec
UPDATE notes
SET nombre = ?, contenido = ?
WHERE id = ?;

-- name: DeleteNote :exec
DELETE FROM notes
WHERE id = ?;

-- name: LinkTagToNote :exec
INSERT INTO note_tags (note_id, tag_id)
VALUES (?, ?);

-- name: GetTagsForNote :many
SELECT t.* FROM tags t
JOIN note_tags nt ON t.id = nt.tag_id
WHERE nt.note_id = ?;
```

Explicación de la sintaxis de sqlc:

* ```-- name: CreateTag :one```: Define una función llamada ```CreateTag```. El comando ```:one``` le dice a ```sqlc``` que espera una única fila como resultado.
* ```:many```: Espera múltiples filas como resultado (generará un slice).
* ```:exec```: La consulta no devuelve filas (por ejemplo, UPDATE o DELETE).
* ```RETURNING *```: Es una sintaxis de SQL (soportada por SQLite y Postgres) que devuelve la fila que se acaba de insertar.

Ejecutar generador
```
sqlc generate
```
si no se instalo global:
```
~/go/bin/sqlc generate
``` 

En la carpeta ```internal/db``` se generan los archivos ```db.go  models.go  querier.go  query.sql.go```
* ```internal/db/db.go```: Contiene la interfaz Querier y el struct Queries.
* ```internal/db/models.go```: ¡Contiene los structs Note y Tag generados a partir del esquema (Ya puedes eliminar el archivo internal/models/models.go que se creo manualmente)
* ```internal/db/query.sql.go```: Contiene la implementación de cada consulta que se definió, con código Go seguro y tipado.

## Autenticación
Instalar librería para JWT
```
go get github.com/golang-jwt/jwt/v5
```
Instalar librería para cargar variables de entorno desde un archivo .env
```
go get github.com/joho/godotenv
```
Crear archivo .env y un JWT_SECRET CON ```openssl rand -base64 32```
```
JWT_SECRET="mi-super-secreto-que-nadie-sabe-123"
```
Actualizar el esquema (sql/schema/schema.sql):
```sql
CREATE TABLE IF NOT EXISTS users (
    "id"            INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "username"      TEXT NOT NULL UNIQUE,
    "password_hash" TEXT NOT NULL
);
```
Actualizar las consultas (sql/queries/query.sql):
```sql
INSERT INTO users (username, password_hash)
VALUES (?, ?)
RETURNING *;

-- name: GetUserByUsername :one
SELECT * FROM users
WHERE username = ? LIMIT 1;
```
Ejecutar generador ```sqlc generate```

### Crear los archivos con la lógica de autenticación:
internal/auth/handler.go

```go
package auth

import (
	"net/http"
	"time"

	"github.com/Calevin/go_htmx_crud/internal/db"
	"github.com/golang-jwt/jwt/v5"
	"golang.org/x/crypto/bcrypt"
)

// Se definen los claims para el token.
// Se incluye RegisteredClaims para tener los campos estándar como `ExpiresAt`.
type Claims struct {
	Username string `json:"username"`
	jwt.RegisteredClaims
}

// GenerateJWT crea un nuevo token JWT para un usuario.
func GenerateJWT(username string, secretKey []byte) (string, error) {
	// Tiempo de expiración del token (ej. 24 horas)
	expirationTime := time.Now().Add(24 * time.Hour)

	claims := &Claims{
		Username: username,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(expirationTime),
		},
	}

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString(secretKey)
}

// LoginHandler procesa la petición de login.
func LoginHandler(queries *db.Queries, jwtSecret []byte) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		// 1. Se parsean las credenciales del formulario
		if err := r.ParseForm(); err != nil {
			http.Error(w, "Error al parsear el formulario", http.StatusBadRequest)
			return
		}
		username := r.FormValue("username")
		password := r.FormValue("password")

		// 2. Se obtiene el usuario de la BD
		user, err := queries.GetUserByUsername(r.Context(), username)
		if err != nil {
			// Mensaje genérico no revela información
			http.Error(w, "Credenciales inválidas", http.StatusUnauthorized)
			return
		}

		// 3. Se compara el hash de la contraseña con la contraseña enviada
		err = bcrypt.CompareHashAndPassword([]byte(user.PasswordHash), []byte(password))
		if err != nil {
			http.Error(w, "Credenciales inválidas", http.StatusUnauthorized)
			return
		}

		// 4. Se genera el token JWT
		tokenString, err := GenerateJWT(user.Username, jwtSecret)
		if err != nil {
			http.Error(w, "Error al generar el token", http.StatusInternalServerError)
			return
		}

		// 5. Se establece el token en una cookie HttpOnly
		// HttpOnly previene que el token sea accedido por JavaScript (protección XSS)
		http.SetCookie(w, &http.Cookie{
			Name:     "token",
			Value:    tokenString,
			Expires:  time.Now().Add(24 * time.Hour),
			HttpOnly: true,
			Path:     "/", // Disponible en todo el sitio
			SameSite: http.SameSiteLaxMode,
		})

		// Usando HTMX se redirecciona
		w.Header().Set("HX-Redirect", "/notas")
		w.WriteHeader(http.StatusOK)
	}
}
```
### Crear middleware de autenticación
Un middleware es una función que se ejecuta antes que los handlers. Se  usara para proteger rutas, verificando que cada petición tenga un token JWT válido.
```internal/middleware/auth.go```
```go
package middleware

import (
	"context"
	"net/http"

	"github.com/Calevin/go_htmx_crud/internal/auth"
	"github.com/golang-jwt/jwt/v5"
)

// contextKey para pasar datos de forma segura entre middlewares y handlers.
type contextKey string

const UserContextKey = contextKey("user")

// Authenticator es un middleware de Chi que verifica el token JWT.
func Authenticator(jwtSecret []byte) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			// 1. Se obtiene el token de la cookie
			cookie, err := r.Cookie("token")
			if err != nil {
				// Si no hay cookie, el usuario no está autenticado
				http.Redirect(w, r, "/login-page", http.StatusSeeOther) // Redirige a la página de login
				return
			}
			tokenString := cookie.Value

			// 2. Se parsea y valida el token
			claims := &auth.Claims{}
			token, err := jwt.ParseWithClaims(tokenString, claims, func(token *jwt.Token) (interface{}, error) {
				return jwtSecret, nil
			})

			if err != nil || !token.Valid {
				// Token inválido o expirado
				http.Redirect(w, r, "/login-page", http.StatusSeeOther)
				return
			}

			// 3. Se guarda la información del usuario en el contexto de la petición
			// para que los siguientes handlers puedan acceder a ella.
			ctx := context.WithValue(r.Context(), UserContextKey, claims)
			next.ServeHTTP(w, r.WithContext(ctx))
		})
	}
}
```

### Actualizar main.go:
```go
	// Cargar variables de entorno desde el archivo .env
	if err := godotenv.Load(); err != nil {
		log.Println("No se encontró el archivo .env, usando variables de entorno del sistema.")
	}

	jwtSecret := []byte(os.Getenv("JWT_SECRET"))
	if len(jwtSecret) == 0 {
		log.Fatal("La variable de entorno JWT_SECRET no está definida.")
	}

	// ... CÓDIGO EXISTENTE...

	// Middleware que loguea las peticiones en la consola
	r.Use(middleware.Logger)
	r.Use(middleware.Recoverer)

	// --- Rutas Públicas ---
	// Endpoint que procesa el formulario de login
	r.Post("/login", auth.LoginHandler(queries, jwtSecret))
	// Futura ruta para mostrar el formulario de login con HTMX
	r.Get("/login-page", func(w http.ResponseWriter, r *http.Request) {
		// Aquí se servira el HTML del formulario de login
		w.Write([]byte("Esta será la página de login. Envía un POST a /login."))
	})

	// --- Rutas Protegidas ---
	// Grupo de rutas que usarán el middleware de autenticación
	r.Group(func(r chi.Router) {
		r.Use(authMiddleware.Authenticator(jwtSecret))

		// Todas las rutas aquí dentro requerirán un JWT válido.
		r.Get("/notas", func(w http.ResponseWriter, r *http.Request) {
			// Se accede a los claims desde el contexto
			claims := r.Context().Value(authMiddleware.UserContextKey).(*auth.Claims)
			response := "Bienvenido, " + claims.Username + "! Aquí estarán tus notas."
			w.Write([]byte(response))
		})
	})
```