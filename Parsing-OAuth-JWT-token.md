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

## Important Notes:

- This code **does NOT validate** the token signature - it only parses and displays the content
- For production, you should use a proper JWT validation library like `github.com/golang-jwt/jwt/v5` or `github.com/lestrrat-go/jwx`
- Microsoft Entra ID tokens may have audience (`aud`) as either a string or array
- Custom claims can be accessed directly from the `claims` map

Would you like me to add token validation using a proper JWT library, or show you how to integrate this with a specific HTTP framework like Gin or Echo?