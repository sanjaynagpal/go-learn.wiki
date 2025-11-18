A Go function that will print oauth2 token from Entra ID with custom claims to a log file.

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

	"github.com/golang-jwt/jwt/v5"
	"golang.org/x/oauth2"
)

// CustomClaims represents the token claims including custom ones
type CustomClaims struct {
	jwt.RegisteredClaims
	Oid               string   `json:"oid,omitempty"`
	Tid               string   `json:"tid,omitempty"`
	Upn               string   `json:"upn,omitempty"`
	Email             string   `json:"email,omitempty"`
	Name              string   `json:"name,omitempty"`
	Groups            []string `json:"groups,omitempty"`
	Roles             []string `json:"roles,omitempty"`
	PreferredUsername string   `json:"preferred_username,omitempty"`
	// Add your custom claims here
	CustomAttribute1 string `json:"custom_attribute1,omitempty"`
	CustomAttribute2 string `json:"custom_attribute2,omitempty"`
}

// Config holds the OAuth2 configuration
type Config struct {
	ClientID     string
	TenantID     string
	RedirectURL  string
	Scopes       []string
	LogFile      string
}

// generateCodeVerifier creates a random code verifier for PKCE
func generateCodeVerifier() (string, error) {
	b := make([]byte, 32)
	_, err := rand.Read(b)
	if err != nil {
		return "", err
	}
	return base64.RawURLEncoding.EncodeToString(b), nil
}

// generateCodeChallenge creates the code challenge from the verifier
func generateCodeChallenge(verifier string) string {
	hash := sha256.Sum256([]byte(verifier))
	return base64.RawURLEncoding.EncodeToString(hash[:])
}

// setupLogger creates and returns a logger that writes to a file
func setupLogger(logFile string) (*log.Logger, *os.File, error) {
	file, err := os.OpenFile(logFile, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
	if err != nil {
		return nil, nil, err
	}
	logger := log.New(file, "", log.LstdFlags)
	return logger, file, nil
}

// parseTokenClaims parses the JWT token and extracts all claims
func parseTokenClaims(tokenString string) (*CustomClaims, map[string]interface{}, error) {
	// Parse without validation (Entra ID tokens are already validated by the OAuth2 flow)
	// In production, you should validate the signature with Entra ID's public keys
	parser := jwt.NewParser(jwt.WithoutClaimsValidation())
	
	claims := &CustomClaims{}
	token, _, err := parser.ParseUnverified(tokenString, claims)
	if err != nil {
		return nil, nil, fmt.Errorf("failed to parse token: %w", err)
	}

	// Get all claims as a map for logging any additional custom claims
	allClaims := make(map[string]interface{})
	if mapClaims, ok := token.Claims.(jwt.MapClaims); ok {
		for k, v := range mapClaims {
			allClaims[k] = v
		}
	}

	return claims, allClaims, nil
}

// logTokenToFile logs the OAuth2 token and parsed claims to a file
func logTokenToFile(logger *log.Logger, token *oauth2.Token) error {
	logger.Println("==================== New Token ====================")
	logger.Printf("Token Type: %s", token.TokenType)
	logger.Printf("Access Token: %s", token.AccessToken)
	logger.Printf("Expires At: %s", token.Expiry.Format(time.RFC3339))
	
	if token.RefreshToken != "" {
		logger.Printf("Refresh Token: %s", token.RefreshToken)
	}

	// Parse ID Token if present
	if idToken, ok := token.Extra("id_token").(string); ok && idToken != "" {
		logger.Println("\n--- ID Token Claims ---")
		logger.Printf("Raw ID Token: %s", idToken)
		
		claims, allClaims, err := parseTokenClaims(idToken)
		if err != nil {
			logger.Printf("Error parsing ID token: %v", err)
			return err
		}

		// Log structured claims
		logger.Printf("Subject (sub): %s", claims.Subject)
		logger.Printf("Issuer (iss): %s", claims.Issuer)
		logger.Printf("Object ID (oid): %s", claims.Oid)
		logger.Printf("Tenant ID (tid): %s", claims.Tid)
		logger.Printf("UPN: %s", claims.Upn)
		logger.Printf("Email: %s", claims.Email)
		logger.Printf("Name: %s", claims.Name)
		logger.Printf("Preferred Username: %s", claims.PreferredUsername)
		
		if len(claims.Groups) > 0 {
			logger.Printf("Groups: %v", claims.Groups)
		}
		if len(claims.Roles) > 0 {
			logger.Printf("Roles: %v", claims.Roles)
		}
		
		// Log custom claims
		logger.Printf("Custom Attribute 1: %s", claims.CustomAttribute1)
		logger.Printf("Custom Attribute 2: %s", claims.CustomAttribute2)

		// Log all claims as JSON for complete visibility
		logger.Println("\n--- All Claims (JSON) ---")
		claimsJSON, _ := json.MarshalIndent(allClaims, "", "  ")
		logger.Println(string(claimsJSON))
	}

	// Parse Access Token
	logger.Println("\n--- Access Token Claims ---")
	logger.Printf("Raw Access Token: %s", token.AccessToken)
	
	claims, allClaims, err := parseTokenClaims(token.AccessToken)
	if err != nil {
		logger.Printf("Error parsing access token: %v", err)
		return err
	}

	// Log structured claims
	logger.Printf("Subject (sub): %s", claims.Subject)
	logger.Printf("Issuer (iss): %s", claims.Issuer)
	logger.Printf("Audience (aud): %v", claims.Audience)
	
	// Log all claims as JSON
	logger.Println("\n--- All Access Token Claims (JSON) ---")
	claimsJSON, _ := json.MarshalIndent(allClaims, "", "  ")
	logger.Println(string(claimsJSON))

	logger.Println("===================================================\n")
	
	return nil
}

// GetOAuth2Token authenticates with Entra ID using PKCE and returns the token
func GetOAuth2Token(cfg Config) (*oauth2.Token, error) {
	// Setup logger
	logger, logFile, err := setupLogger(cfg.LogFile)
	if err != nil {
		return nil, fmt.Errorf("failed to setup logger: %w", err)
	}
	defer logFile.Close()

	// Generate PKCE code verifier and challenge
	codeVerifier, err := generateCodeVerifier()
	if err != nil {
		return nil, fmt.Errorf("failed to generate code verifier: %w", err)
	}
	codeChallenge := generateCodeChallenge(codeVerifier)

	logger.Printf("Generated PKCE code verifier: %s", codeVerifier)
	logger.Printf("Generated PKCE code challenge: %s", codeChallenge)

	// Configure OAuth2
	oauth2Config := &oauth2.Config{
		ClientID: cfg.ClientID,
		Endpoint: oauth2.Endpoint{
			AuthURL:  fmt.Sprintf("https://login.microsoftonline.com/%s/oauth2/v2.0/authorize", cfg.TenantID),
			TokenURL: fmt.Sprintf("https://login.microsoftonline.com/%s/oauth2/v2.0/token", cfg.TenantID),
		},
		RedirectURL: cfg.RedirectURL,
		Scopes:      cfg.Scopes,
	}

	// Create channel to receive authorization code
	codeChan := make(chan string)
	errChan := make(chan error)

	// Setup local server to receive callback
	server := &http.Server{Addr: ":8080"}
	
	http.HandleFunc("/callback", func(w http.ResponseWriter, r *http.Request) {
		code := r.URL.Query().Get("code")
		if code == "" {
			err := fmt.Errorf("no code in callback")
			errChan <- err
			http.Error(w, err.Error(), http.StatusBadRequest)
			return
		}
		
		fmt.Fprintf(w, "Authorization successful! You can close this window.")
		codeChan <- code
	})

	// Start server in goroutine
	go func() {
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			errChan <- err
		}
	}()

	// Build authorization URL with PKCE
	authURL := oauth2Config.AuthCodeURL("state",
		oauth2.SetAuthURLParam("code_challenge", codeChallenge),
		oauth2.SetAuthURLParam("code_challenge_method", "S256"),
	)

	logger.Printf("Authorization URL: %s", authURL)
	fmt.Printf("Please visit this URL to authorize the application:\n%s\n", authURL)

	// Wait for authorization code or error
	var code string
	select {
	case code = <-codeChan:
		logger.Println("Received authorization code")
	case err := <-errChan:
		return nil, fmt.Errorf("error during authorization: %w", err)
	case <-time.After(5 * time.Minute):
		return nil, fmt.Errorf("timeout waiting for authorization")
	}

	// Shutdown server
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	server.Shutdown(ctx)

	// Exchange code for token with PKCE verifier
	token, err := oauth2Config.Exchange(
		context.Background(),
		code,
		oauth2.SetAuthURLParam("code_verifier", codeVerifier),
	)
	if err != nil {
		return nil, fmt.Errorf("failed to exchange code for token: %w", err)
	}

	logger.Println("Successfully obtained OAuth2 token")
	
	// Log the token and claims to file
	if err := logTokenToFile(logger, token); err != nil {
		return nil, fmt.Errorf("failed to log token: %w", err)
	}

	return token, nil
}

func main() {
	config := Config{
		ClientID:    "your-client-id",                    // Replace with your Entra ID app client ID
		TenantID:    "your-tenant-id",                    // Replace with your tenant ID or "common"
		RedirectURL: "http://localhost:8080/callback",
		Scopes: []string{
			"openid",
			"profile",
			"email",
			"offline_access", // For refresh token
			// Add your custom scopes here
		},
		LogFile: "oauth2_tokens.log",
	}

	token, err := GetOAuth2Token(config)
	if err != nil {
		log.Fatalf("Failed to get OAuth2 token: %v", err)
	}

	fmt.Printf("Successfully obtained and logged token. Check %s for details.\n", config.LogFile)
	fmt.Printf("Token expires at: %s\n", token.Expiry.Format(time.RFC3339))
}
```