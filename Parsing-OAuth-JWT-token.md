I'll help you parse and examine a JWT token from Microsoft Entra ID in Go. Here's a complete solution:I've created a comprehensive JWT parser for Go that will help you examine Microsoft Entra ID tokens. Here are the key features:

## Key Functions:

1. **ParseJWT()** - Decodes the token and extracts all claims as a map
2. **ParseAndLogJWT()** - Parses and logs all claims in a readable format
3. **GetClaim()** - Retrieves a specific claim value
4. **TokenHandler()** - Example of how to use it in your service

## Usage in your HTTP service:

```go
// In your HTTP handler
func MyHandler(w http.ResponseWriter, r *http.Request) {
    // Extract token from Authorization header
    authHeader := r.Header.Get("Authorization")
    
    // Parse and log the token
    ParseAndLogJWT(authHeader)
    
    // Or get specific claims
    claims, err := ParseJWT(authHeader)
    if err != nil {
        log.Printf("Error: %v", err)
        http.Error(w, "Invalid token", http.StatusUnauthorized)
        return
    }
    
    // Access custom claims
    if customValue, ok := claims["your_custom_claim"].(string); ok {
        log.Printf("Custom claim: %s", customValue)
    }
}
```

```go
package main

import (
	"encoding/base64"
	"encoding/json"
	"fmt"
	"log"
	"strings"
)

// StandardClaims represents common JWT claims
type StandardClaims struct {
	Iss   string   `json:"iss"`   // Issuer
	Sub   string   `json:"sub"`   // Subject
	Aud   interface{} `json:"aud"` // Audience (can be string or []string)
	Exp   int64    `json:"exp"`   // Expiration time
	Nbf   int64    `json:"nbf"`   // Not before
	Iat   int64    `json:"iat"`   // Issued at
	Jti   string   `json:"jti"`   // JWT ID
	Name  string   `json:"name"`  // Name
	Email string   `json:"email"` // Email
	Roles []string `json:"roles"` // Roles
}

// ParseJWT parses a JWT token without validation and returns the claims
func ParseJWT(tokenString string) (map[string]interface{}, error) {
	// Remove "Bearer " prefix if present
	tokenString = strings.TrimPrefix(tokenString, "Bearer ")
	tokenString = strings.TrimSpace(tokenString)

	// Split the token into parts
	parts := strings.Split(tokenString, ".")
	if len(parts) != 3 {
		return nil, fmt.Errorf("invalid token format: expected 3 parts, got %d", len(parts))
	}

	// Decode the payload (second part)
	payload, err := base64.RawURLEncoding.DecodeString(parts[1])
	if err != nil {
		return nil, fmt.Errorf("failed to decode payload: %w", err)
	}

	// Parse JSON
	var claims map[string]interface{}
	if err := json.Unmarshal(payload, &claims); err != nil {
		return nil, fmt.Errorf("failed to parse claims: %w", err)
	}

	return claims, nil
}

// ParseAndLogJWT parses the JWT and logs all claims
func ParseAndLogJWT(tokenString string) {
	claims, err := ParseJWT(tokenString)
	if err != nil {
		log.Printf("Error parsing JWT: %v", err)
		return
	}

	// Pretty print the claims
	claimsJSON, err := json.MarshalIndent(claims, "", "  ")
	if err != nil {
		log.Printf("Error marshaling claims: %v", err)
		return
	}

	log.Println("JWT Claims:")
	log.Println(string(claimsJSON))

	// Access specific claims
	log.Println("\n--- Standard Claims ---")
	if sub, ok := claims["sub"].(string); ok {
		log.Printf("Subject (sub): %s", sub)
	}
	if iss, ok := claims["iss"].(string); ok {
		log.Printf("Issuer (iss): %s", iss)
	}
	if exp, ok := claims["exp"].(float64); ok {
		log.Printf("Expiration (exp): %f", exp)
	}
	if name, ok := claims["name"].(string); ok {
		log.Printf("Name: %s", name)
	}
	if email, ok := claims["email"].(string); ok {
		log.Printf("Email: %s", email)
	}

	// Access custom claims
	log.Println("\n--- Custom Claims ---")
	for key, value := range claims {
		// Skip standard claims
		if key != "sub" && key != "iss" && key != "exp" && key != "nbf" && 
		   key != "iat" && key != "aud" && key != "jti" && key != "name" && key != "email" {
			log.Printf("%s: %v", key, value)
		}
	}

	// Example: Access specific custom claims
	if roles, ok := claims["roles"].([]interface{}); ok {
		log.Println("\nRoles:")
		for _, role := range roles {
			log.Printf("  - %v", role)
		}
	}
}

// GetClaim retrieves a specific claim from the token
func GetClaim(tokenString, claimName string) (interface{}, error) {
	claims, err := ParseJWT(tokenString)
	if err != nil {
		return nil, err
	}

	value, exists := claims[claimName]
	if !exists {
		return nil, fmt.Errorf("claim '%s' not found", claimName)
	}

	return value, nil
}

// Example HTTP handler
func TokenHandler(tokenString string) {
	log.Println("Received token, parsing...")
	ParseAndLogJWT(tokenString)

	// Check specific claim
	email, err := GetClaim(tokenString, "email")
	if err != nil {
		log.Printf("Email claim not found: %v", err)
	} else {
		log.Printf("User email: %v", email)
	}

	// Check custom claim example
	customClaim, err := GetClaim(tokenString, "custom_claim_name")
	if err != nil {
		log.Printf("Custom claim not found: %v", err)
	} else {
		log.Printf("Custom claim value: %v", customClaim)
	}
}

func main() {
	// Example usage
	exampleToken := "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiZW1haWwiOiJqb2huQGV4YW1wbGUuY29tIiwicm9sZXMiOlsiYWRtaW4iLCJ1c2VyIl0sImN1c3RvbV9jbGFpbSI6ImN1c3RvbV92YWx1ZSIsImlhdCI6MTUxNjIzOTAyMn0.placeholder"

	TokenHandler(exampleToken)
}
```

## Graceful Shutdown Features:

1. **Signal Handling** - Catches `SIGINT` (Ctrl+C) and `SIGTERM` (docker stop, kubernetes termination)
2. **30-Second Timeout** - Gives existing requests up to 30 seconds to complete
3. **Health Check Endpoint** - Added `/health` for container orchestration
4. **Proper Cleanup** - Ensures all connections are closed cleanly

## How it works:

```
1. Server starts in a goroutine
2. Main thread waits for shutdown signal
3. On signal (Ctrl+C or SIGTERM):
   - Stops accepting new requests
   - Waits up to 30 seconds for active requests to finish
   - Closes all connections
   - Exits cleanly
```

## Testing:

```bash
# Start the server
go run main.go

# In another terminal, make a request
curl http://localhost:8080/health

# Press Ctrl+C in the server terminal
# You'll see:
# Received signal: interrupt. Shutting down server...
# Gracefully shutting down server...
# Server shutdown complete
```

## Benefits:

- ✅ No dropped requests during deployment
- ✅ Clean database connection closures
- ✅ Works with Docker, Kubernetes, systemd
- ✅ Prevents data corruption from forced shutdowns

The 30-second timeout is configurable - you can adjust it based on your longest-running request duration. For very long-running operations, you might want to increase it to 60 seconds or more.

```go
package main

import (
	"context"
	"encoding/base64"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"

	"github.com/gin-gonic/gin"
)

// StandardClaims represents common JWT claims
type StandardClaims struct {
	Iss   string      `json:"iss"`   // Issuer
	Sub   string      `json:"sub"`   // Subject
	Aud   interface{} `json:"aud"`   // Audience (can be string or []string)
	Exp   int64       `json:"exp"`   // Expiration time
	Nbf   int64       `json:"nbf"`   // Not before
	Iat   int64       `json:"iat"`   // Issued at
	Jti   string      `json:"jti"`   // JWT ID
	Name  string      `json:"name"`  // Name
	Email string      `json:"email"` // Email
	Roles []string    `json:"roles"` // Roles
}

// ParseJWT parses a JWT token without validation and returns the claims
func ParseJWT(tokenString string) (map[string]interface{}, error) {
	// Remove "Bearer " prefix if present
	tokenString = strings.TrimPrefix(tokenString, "Bearer ")
	tokenString = strings.TrimSpace(tokenString)

	// Split the token into parts
	parts := strings.Split(tokenString, ".")
	if len(parts) != 3 {
		return nil, fmt.Errorf("invalid token format: expected 3 parts, got %d", len(parts))
	}

	// Decode the payload (second part)
	payload, err := base64.RawURLEncoding.DecodeString(parts[1])
	if err != nil {
		return nil, fmt.Errorf("failed to decode payload: %w", err)
	}

	// Parse JSON
	var claims map[string]interface{}
	if err := json.Unmarshal(payload, &claims); err != nil {
		return nil, fmt.Errorf("failed to parse claims: %w", err)
	}

	return claims, nil
}

// ParseAndLogJWT parses the JWT and logs all claims
func ParseAndLogJWT(tokenString string) (map[string]interface{}, error) {
	claims, err := ParseJWT(tokenString)
	if err != nil {
		log.Printf("Error parsing JWT: %v", err)
		return nil, err
	}

	// Pretty print the claims
	claimsJSON, err := json.MarshalIndent(claims, "", "  ")
	if err != nil {
		log.Printf("Error marshaling claims: %v", err)
		return claims, err
	}

	log.Println("=== JWT Claims ===")
	log.Println(string(claimsJSON))

	// Access specific claims
	log.Println("\n--- Standard Claims ---")
	if sub, ok := claims["sub"].(string); ok {
		log.Printf("Subject (sub): %s", sub)
	}
	if iss, ok := claims["iss"].(string); ok {
		log.Printf("Issuer (iss): %s", iss)
	}
	if exp, ok := claims["exp"].(float64); ok {
		log.Printf("Expiration (exp): %f", exp)
	}
	if name, ok := claims["name"].(string); ok {
		log.Printf("Name: %s", name)
	}
	if email, ok := claims["email"].(string); ok {
		log.Printf("Email: %s", email)
	}

	// Access custom claims
	log.Println("\n--- Custom Claims ---")
	for key, value := range claims {
		// Skip standard claims
		if key != "sub" && key != "iss" && key != "exp" && key != "nbf" &&
			key != "iat" && key != "aud" && key != "jti" && key != "name" && key != "email" {
			log.Printf("%s: %v", key, value)
		}
	}

	// Example: Access specific custom claims
	if roles, ok := claims["roles"].([]interface{}); ok {
		log.Println("\nRoles:")
		for _, role := range roles {
			log.Printf("  - %v", role)
		}
	}

	return claims, nil
}

// JWTMiddleware is a Gin middleware that extracts and logs JWT claims
func JWTMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		// Get the Authorization header
		authHeader := c.GetHeader("Authorization")
		if authHeader == "" {
			log.Println("No Authorization header found")
			c.JSON(http.StatusUnauthorized, gin.H{"error": "Authorization header required"})
			c.Abort()
			return
		}

		// Parse and log the token
		claims, err := ParseAndLogJWT(authHeader)
		if err != nil {
			log.Printf("Failed to parse JWT: %v", err)
			c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid token format"})
			c.Abort()
			return
		}

		// Store claims in context for use in handlers
		c.Set("claims", claims)
		c.Next()
	}
}

// GetClaimsFromContext retrieves claims from Gin context
func GetClaimsFromContext(c *gin.Context) (map[string]interface{}, bool) {
	claims, exists := c.Get("claims")
	if !exists {
		return nil, false
	}
	claimsMap, ok := claims.(map[string]interface{})
	return claimsMap, ok
}

// Protected endpoint example
func protectedHandler(c *gin.Context) {
	claims, exists := GetClaimsFromContext(c)
	if !exists {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Claims not found"})
		return
	}

	// Access specific claims
	email := claims["email"]
	name := claims["name"]
	
	// Access custom claims
	customClaim := claims["custom_claim_name"]

	c.JSON(http.StatusOK, gin.H{
		"message":      "Access granted",
		"email":        email,
		"name":         name,
		"custom_claim": customClaim,
		"all_claims":   claims,
	})
}

// Debug endpoint to view all token claims
func debugTokenHandler(c *gin.Context) {
	claims, exists := GetClaimsFromContext(c)
	if !exists {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Claims not found"})
		return
	}

	c.JSON(http.StatusOK, gin.H{
		"claims": claims,
	})
}

// Public endpoint (no JWT required)
func publicHandler(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{
		"message": "This is a public endpoint",
	})
}

// Check specific custom claim example
func adminOnlyHandler(c *gin.Context) {
	claims, exists := GetClaimsFromContext(c)
	if !exists {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "Claims not found"})
		return
	}

	// Check for admin role in custom claims
	roles, ok := claims["roles"].([]interface{})
	if !ok {
		c.JSON(http.StatusForbidden, gin.H{"error": "No roles found"})
		return
	}

	isAdmin := false
	for _, role := range roles {
		if roleStr, ok := role.(string); ok && roleStr == "admin" {
			isAdmin = true
			break
		}
	}

	if !isAdmin {
		c.JSON(http.StatusForbidden, gin.H{"error": "Admin access required"})
		return
	}

	c.JSON(http.StatusOK, gin.H{
		"message": "Admin access granted",
		"roles":   roles,
	})
}

func main() {
	// Create Gin router
	router := gin.Default()

	// Public routes (no authentication)
	router.GET("/public", publicHandler)
	
	// Health check endpoint
	router.GET("/health", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "healthy"})
	})

	// Protected routes (require JWT)
	protected := router.Group("/api")
	protected.Use(JWTMiddleware())
	{
		protected.GET("/protected", protectedHandler)
		protected.GET("/debug-token", debugTokenHandler)
		protected.GET("/admin", adminOnlyHandler)
		
		// Example: user profile endpoint
		protected.GET("/profile", func(c *gin.Context) {
			claims, _ := GetClaimsFromContext(c)
			c.JSON(http.StatusOK, gin.H{
				"sub":   claims["sub"],
				"name":  claims["name"],
				"email": claims["email"],
			})
		})
	}

	// Create HTTP server
	srv := &http.Server{
		Addr:    ":8080",
		Handler: router,
	}

	// Start server in a goroutine
	go func() {
		log.Println("Server starting on :8080")
		if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("Failed to start server: %v", err)
		}
	}()

	// Wait for interrupt signal to gracefully shutdown the server
	quit := make(chan os.Signal, 1)
	// Catch SIGINT (Ctrl+C) and SIGTERM (docker stop, kubernetes)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	
	// Block until we receive signal
	sig := <-quit
	log.Printf("Received signal: %v. Shutting down server...", sig)

	// Create context with timeout for shutdown
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	// Attempt graceful shutdown
	log.Println("Gracefully shutting down server...")
	if err := srv.Shutdown(ctx); err != nil {
		log.Printf("Server forced to shutdown: %v", err)
	}

	log.Println("Server shutdown complete")
}
```
