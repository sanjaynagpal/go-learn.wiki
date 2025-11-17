A Go lang function that will print oauth2 token from Entra ID in a log file.

```go
package main

import (
	"context"
	"crypto/rand"
	"crypto/sha256"
	"encoding/base64"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"os"
	"time"

	"golang.org/x/oauth2"
	"golang.org/x/oauth2/microsoft"
)

// CustomClaims represents the structure of custom claims in the token
type CustomClaims struct {
	Oid               string   `json:"oid"`
	Tid               string   `json:"tid"`
	PreferredUsername string   `json:"preferred_username"`
	Name              string   `json:"name"`
	Email             string   `json:"email"`
	Roles             []string `json:"roles"`
	Groups            []string `json:"groups"`
	// Add your custom claims here
	CustomClaim1 string `json:"custom_claim_1"`
	CustomClaim2 string `json:"custom_claim_2"`
}

// PKCEParams holds the PKCE code verifier and challenge
type PKCEParams struct {
	CodeVerifier  string
	CodeChallenge string
}

// generatePKCE generates PKCE code verifier and challenge
func generatePKCE() (*PKCEParams, error) {
	// Generate code verifier (43-128 characters)
	verifier := make([]byte, 32)
	if _, err := rand.Read(verifier); err != nil {
		return nil, err
	}
	codeVerifier := base64.RawURLEncoding.EncodeToString(verifier)

	// Generate code challenge (SHA256 hash of verifier)
	hash := sha256.Sum256([]byte(codeVerifier))
	codeChallenge := base64.RawURLEncoding.EncodeToString(hash[:])

	return &PKCEParams{
		CodeVerifier:  codeVerifier,
		CodeChallenge: codeChallenge,
	}, nil
}

// setupLogger creates and returns a logger that writes to a file
func setupLogger(logFile string) (*log.Logger, *os.File, error) {
	file, err := os.OpenFile(logFile, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
	if err != nil {
		return nil, nil, err
	}

	logger := log.New(file, "", log.LstdFlags)
	return logger, file, nil
}

// logOAuth2Token logs the OAuth2 token and custom claims to a file
func logOAuth2Token(token *oauth2.Token, logger *log.Logger) error {
	logger.Println("=== OAuth2 Token Information ===")
	logger.Printf("Access Token: %s\n", token.AccessToken)
	logger.Printf("Token Type: %s\n", token.TokenType)
	logger.Printf("Expiry: %s\n", token.Expiry.Format(time.RFC3339))
	logger.Printf("Refresh Token: %s\n", token.RefreshToken)

	// Extract and log ID token if present
	idToken, ok := token.Extra("id_token").(string)
	if ok {
		logger.Printf("ID Token: %s\n", idToken)

		// Parse and log custom claims from ID token
		claims, err := parseIDTokenClaims(idToken)
		if err != nil {
			logger.Printf("Error parsing ID token claims: %v\n", err)
			return err
		}

		logger.Println("\n=== Custom Claims ===")
		claimsJSON, err := json.MarshalIndent(claims, "", "  ")
		if err != nil {
			logger.Printf("Error marshaling claims: %v\n", err)
			return err
		}
		logger.Printf("%s\n", string(claimsJSON))
	}

	logger.Println("=== End of Token Information ===\n")
	return nil
}

// parseIDTokenClaims parses the ID token and extracts custom claims
func parseIDTokenClaims(idToken string) (*CustomClaims, error) {
	// Split the JWT token (header.payload.signature)
	// For production, use a proper JWT library like github.com/golang-jwt/jwt/v5
	parts := splitToken(idToken)
	if len(parts) != 3 {
		return nil, fmt.Errorf("invalid token format")
	}

	// Decode the payload (second part)
	payload, err := base64.RawURLEncoding.DecodeString(parts[1])
	if err != nil {
		// Try standard base64 if URL encoding fails
		payload, err = base64.StdEncoding.DecodeString(parts[1])
		if err != nil {
			return nil, fmt.Errorf("failed to decode token payload: %w", err)
		}
	}

	// Parse the claims
	var claims CustomClaims
	if err := json.Unmarshal(payload, &claims); err != nil {
		return nil, fmt.Errorf("failed to unmarshal claims: %w", err)
	}

	return &claims, nil
}

// splitToken splits JWT token into parts
func splitToken(token string) []string {
	var parts []string
	var current string
	for _, char := range token {
		if char == '.' {
			parts = append(parts, current)
			current = ""
		} else {
			current += string(char)
		}
	}
	parts = append(parts, current)
	return parts
}

// authenticateWithPKCE performs OAuth2 authentication with PKCE flow
func authenticateWithPKCE(clientID, tenantID, redirectURL string, scopes []string) (*oauth2.Token, error) {
	// Configure OAuth2
	config := &oauth2.Config{
		ClientID: clientID,
		Endpoint: microsoft.AzureADEndpoint(tenantID),
		Scopes:   scopes,
		RedirectURL: redirectURL,
	}

	// Generate PKCE parameters
	pkce, err := generatePKCE()
	if err != nil {
		return nil, fmt.Errorf("failed to generate PKCE: %w", err)
	}

	// Create authorization URL with PKCE challenge
	authURL := config.AuthCodeURL("state",
		oauth2.SetAuthURLParam("code_challenge", pkce.CodeChallenge),
		oauth2.SetAuthURLParam("code_challenge_method", "S256"),
	)

	fmt.Printf("Visit this URL to authorize:\n%s\n\n", authURL)

	// Start local server to receive callback
	codeChan := make(chan string)
	errChan := make(chan error)

	server := &http.Server{Addr: ":8080"}

	http.HandleFunc("/callback", func(w http.ResponseWriter, r *http.Request) {
		code := r.URL.Query().Get("code")
		if code == "" {
			errChan <- fmt.Errorf("no code in callback")
			return
		}

		w.Write([]byte("Authentication successful! You can close this window."))
		codeChan <- code
	})

	go func() {
		if err := server.ListenAndServe(); err != http.ErrServerClosed {
			errChan <- err
		}
	}()

	// Wait for the authorization code
	var authCode string
	select {
	case authCode = <-codeChan:
	case err := <-errChan:
		return nil, err
	case <-time.After(5 * time.Minute):
		return nil, fmt.Errorf("timeout waiting for authorization")
	}

	// Shutdown the server
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	server.Shutdown(ctx)

	// Exchange the authorization code for a token with PKCE verifier
	token, err := config.Exchange(context.Background(), authCode,
		oauth2.SetAuthURLParam("code_verifier", pkce.CodeVerifier),
	)
	if err != nil {
		return nil, fmt.Errorf("failed to exchange token: %w", err)
	}

	return token, nil
}

// Main function demonstrating the usage
func main() {
	// Configuration - replace with your values
	clientID := "YOUR_CLIENT_ID"
	tenantID := "YOUR_TENANT_ID"
	redirectURL := "http://localhost:8080/callback"
	logFile := "oauth2_token.log"
	scopes := []string{"openid", "profile", "email", "User.Read"}

	// Setup logger
	logger, file, err := setupLogger(logFile)
	if err != nil {
		log.Fatalf("Failed to setup logger: %v", err)
	}
	defer file.Close()

	// Authenticate with PKCE
	token, err := authenticateWithPKCE(clientID, tenantID, redirectURL, scopes)
	if err != nil {
		log.Fatalf("Authentication failed: %v", err)
	}

	// Log the token and custom claims
	if err := logOAuth2Token(token, logger); err != nil {
		log.Fatalf("Failed to log token: %v", err)
	}

	fmt.Printf("Token successfully logged to %s\n", logFile)
}
```