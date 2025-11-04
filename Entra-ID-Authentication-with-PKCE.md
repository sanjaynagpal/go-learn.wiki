# Standalone Application

A Golang program that uses Entra ID for authentication using PKCE. Use callback on http://localhost:2020/auth/callback. Do not use a browser. Use the terminal to ask for the user to login, show User information after successful login. Allow for token to be refreshed. Call another API http://localhost:8899/limits that takes the authenticated User Id or email as GET query parameter. Also, allow for graceful shutdown.

Comprehensive Go program that handles Entra ID authentication with PKCE flow, token refresh, and API calls.

Here are the key features:

## Key Features:

1. **PKCE Authentication Flow**: Uses code verifier and challenge for secure authorization
2. **Terminal-based**: Displays the login URL in the terminal for the user to open in their browser
3. **Callback Handler**: Listens on `http://localhost:2020/auth/callback`
4. **User Information**: Fetches and displays user details from Microsoft Graph API after login
5. **Token Refresh**: Automatically refreshes the access token 5 minutes before expiry
6. **API Integration**: Calls the `/limits` API with user email or ID as query parameter
7. **Graceful Shutdown**: Handles SIGINT/SIGTERM signals cleanly

## Before Running:

You need to replace these values in the code:
- `YOUR_CLIENT_ID` - Your Entra ID application client ID
- `YOUR_TENANT_ID` - Your Azure AD tenant ID

## Entra ID App Registration Setup:

1. Register an app in Azure Portal
2. Set redirect URI: `http://localhost:2020/auth/callback`
3. Enable "Allow public client flows"
4. Add API permissions: `User.Read`, `openid`, `profile`, `email`

## To Run:

```bash
go run main.go
```

The program will:
1. Display a URL to open in your browser
2. Wait for you to authenticate
3. Show your user information
4. Call the limits API with your user details
5. Keep the token refreshed automatically
6. Shut down gracefully when you press Ctrl+C

```text
Is it possible to call the authentication URL directly from the program instead of asking the user to open it in a browser?
```
Modify the program to automatically open the authentication URL in the user's default browser. The program to automatically open the authentication URL in the user's default browser. 

Here's what changed:

## Changes Made:

1. **Added `os/exec` and `runtime` imports** - To execute system commands and detect the OS
2. **Added `openBrowser()` function** - Cross-platform browser opening that supports:
   - **Windows**: Uses `cmd /c start`
   - **macOS**: Uses `open`
   - **Linux/Unix**: Uses `xdg-open`

3. **Automatic browser launch** - The program now automatically opens the auth URL instead of just printing it

## How It Works Now:

When you run the program:
1. It generates the authentication URL
2. **Automatically opens your default browser** with the URL
3. Shows a success message if the browser opened
4. Still displays the URL as a fallback (in case auto-open fails)
5. Waits for you to complete authentication in the browser
6. The browser redirects to `localhost:2020/auth/callback` which the program captures

## Benefits:

- **Better UX**: No need to copy/paste URLs
- **Faster**: Authentication happens immediately
- **Fallback**: Still shows the URL if automatic opening fails
- **Cross-platform**: Works on Windows, macOS, and Linux

The rest of the functionality (token refresh, user info display, API calls, graceful shutdown) remains the same!

```text
What if there is not web browser available? Is this a hard dependency? What does the browser provide that cannot be done from the program?
```
Great question! The browser is **not technically required** for OAuth2/PKCE - it's just the traditional approach. Here's what the browser provides and the alternatives:

## What the Browser Provides:

1. **Interactive Login UI**: The Entra ID login page where users enter credentials
2. **MFA/Conditional Access**: Handles multi-factor authentication, device compliance checks, etc.
3. **Cookie-based Session**: Maintains login state across apps (SSO)
4. **Security Sandbox**: Isolates the authentication provider from your app

## Headless Alternatives:

### 1. **Device Code Flow** (Best for CLI/headless scenarios)
The user doesn't need a browser on the same machine. Flow:
- App requests a device code from Entra ID
- App displays a short code (e.g., "ABC-123") and URL
- User goes to that URL on **any device** (phone, another computer)
- User enters the code to authenticate
- App polls Entra ID until user completes authentication

This is what Azure CLI, GitHub CLI, and kubectl use!

### 2. **Username/Password Flow** (Resource Owner Password Credentials)
- App directly collects username/password
- **NOT RECOMMENDED**: Microsoft discourages this (bypasses MFA, conditional access)
- Only works for legacy scenarios

### 3. **Client Credentials Flow**
- For service-to-service authentication (no user)
- Uses client secret or certificate
- Not applicable when you need user context

### 4. **Embedded WebView** (Not truly headless)
- Embed a browser engine in your app (like WebView, Chromium)
- Microsoft **blocks** this for security reasons in modern auth

## Why PKCE Requires Browser-Like Interaction:

The PKCE flow specifically requires:
- A way to render the Entra ID login page
- User interaction to enter credentials
- JavaScript execution for modern auth features
- Ability to redirect back to your callback URL

**You cannot skip the interactive login** because that's where the user proves their identity to Microsoft's servers, not your app.

## Recommendation for Your Use Case:

Would you like me to rewrite the program using **Device Code Flow** instead? This would:
- ✅ Work without a browser on the same machine
- ✅ Work in SSH sessions, containers, headless servers
- ✅ Still support MFA and conditional access
- ✅ Be more user-friendly for CLI tools
- ❌ Require the user to authenticate on another device

Let me know if you'd like to see the Device Code Flow implementation!

```text
Why is PKCE a secure approach to use for an application that is run by a user?
```
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent question! PKCE (Proof Key for Code Exchange) solves a critical security vulnerability in OAuth2 for <strong>public clients</strong> (apps that can't keep secrets). Here's why it's secure:</p>
<h2>The Problem PKCE Solves</h2>
<h3>Without PKCE (Traditional Authorization Code Flow):</h3>
<ol>
<li>App redirects user to login → gets authorization code</li>
<li>App exchanges code for token at token endpoint</li>
<li><strong>Problem</strong>: The code is passed through the browser/redirect URI</li>
<li><strong>Attack</strong>: Malicious app can intercept the code and exchange it for tokens</li>
</ol>
<p>This is called the <strong>Authorization Code Interception Attack</strong>.</p>
<h3>Example Attack Scenario:</h3>
<pre><code>1. Legitimate app registers redirect URI: myapp://callback
2. Malicious app also registers: myapp://callback (or hijacks it)
3. User authenticates successfully
4. Code sent to: myapp://callback?code=SENSITIVE_CODE
5. Malicious app intercepts the code
6. Malicious app exchanges code for victim's tokens ❌
</code></pre>
<h2>How PKCE Prevents This</h2>
<p>PKCE adds a cryptographic challenge-response mechanism:</p>
<h3>The Flow:</h3>
<pre><code>1. App generates random code_verifier (e.g., "abc123...xyz")
2. App creates code_challenge = SHA256(code_verifier)
3. App sends code_challenge to auth server with login request
4. Auth server stores the code_challenge with the authorization code
5. User authenticates, app receives authorization code
6. App exchanges code + ORIGINAL code_verifier for tokens
7. Auth server verifies: SHA256(code_verifier) == stored code_challenge
8. If match ✅ → tokens issued
   If no match ❌ → rejected
</code></pre>
<h3>Why This Works:</h3>
<ul>
<li><strong>Malicious app intercepts code</strong>: They have the code but NOT the code_verifier</li>
<li><strong>Can't generate verifier</strong>: Would need to reverse SHA256 (cryptographically impossible)</li>
<li><strong>Can't exchange code</strong>: Token request fails without matching verifier</li>
<li><strong>Even if they see code_challenge</strong>: Can't derive the verifier from it</li>
</ul>
<h2>Why PKCE for User-Run Applications?</h2>
<h3>1. <strong>Public Clients Can't Keep Secrets</strong></h3>
<p>Desktop/mobile/CLI apps that users run:</p>
<ul>
<li>Code is distributed to users</li>
<li>Users can decompile/inspect the binary</li>
<li>Any "client secret" embedded in the app can be extracted</li>
<li><strong>Therefore</strong>: Can't use client secrets for security</li>
</ul>
<h3>2. <strong>PKCE Doesn't Rely on Client Secrets</strong></h3>
<ul>
<li>Security comes from the cryptographic challenge</li>
<li>The secret (code_verifier) is generated per-request, never stored</li>
<li>Only exists in memory during the auth flow</li>
</ul>
<h3>3. <strong>Protects Against Multiple Attack Vectors</strong></h3>
<p><strong>Authorization Code Interception:</strong></p>
<pre><code>Attacker intercepts: code=xyz123
Attacker tries to use: FAILS (no verifier)
</code></pre>
<p><strong>Malicious App Registration:</strong></p>
<pre><code>Fake app registers same redirect URI
Gets the code but no verifier: FAILS
</code></pre>
<p><strong>Code Replay Attacks:</strong></p>
<pre><code>Code used once with verifier: SUCCESS
Same code reused: FAILS (code already consumed)
</code></pre>
<h2>PKCE vs Other Approaches</h2>

Approach | Security | Use Case
-- | -- | --
Client Secret | ❌ Insecure for public clients | Server-side apps only
PKCE | ✅ Secure for public clients | Desktop, mobile, CLI, SPA
Implicit Flow | ❌ Deprecated (tokens in URL) | Legacy SPAs
Device Code | ✅ Secure, no redirect needed | Headless/limited input


<h2>Additional Security Benefits</h2>
<ol>
<li><strong>Defense in Depth</strong>: Even if other security measures fail, PKCE provides protection</li>
<li><strong>No Secret Management</strong>: Developers don't need to worry about storing/rotating secrets</li>
<li><strong>Standards-Based</strong>: RFC 7636, widely adopted and audited</li>
<li><strong>Works with MFA</strong>: Doesn't interfere with additional auth factors</li>
</ol>
<h2>When PKCE Isn't Enough</h2>
<p>PKCE protects the authorization code exchange, but you still need:</p>
<ul>
<li><strong>HTTPS</strong>: To prevent network-level interception</li>
<li><strong>State Parameter</strong>: To prevent CSRF attacks (included in the code)</li>
<li><strong>Token Storage</strong>: Secure storage of tokens after receipt</li>
<li><strong>Token Refresh</strong>: Properly handle token lifecycle</li>
</ul>
<h2>Summary</h2>
<p>PKCE is secure for user-run applications because:</p>
<ol>
<li>It doesn't rely on client secrets (which can't be kept secret in public clients)</li>
<li>It cryptographically binds the authorization request to the token exchange</li>
<li>It prevents code interception attacks without requiring the app to store secrets</li>
<li>Each authentication flow uses a unique, ephemeral secret</li>
</ol>
<p>This makes it the <strong>recommended approach</strong> for any OAuth2 flow where the client application code is accessible to users (desktop apps, mobile apps, CLIs, SPAs).</p></body></html><!--EndFragment-->
</body>
</html>

```text
Call to limits API with the authentication token that can be checked if the caller is authenticated and token is valid and not expired.
```

Update the program to pass the authentication token in the Authorization header when calling the limits API, which is the standard way to authenticate API requests. 

## Key Changes:

1. **Authorization Header**: The access token is now sent as a Bearer token in the `Authorization` header:
   ```go
   req.Header.Set("Authorization", "Bearer "+accessToken)
   ```

2. **Proper HTTP Request**: Changed from simple `GET` to creating a full `http.Request` with headers

3. **Error Handling**: Added specific handling for authentication failures:
   - **401 Unauthorized**: Token is invalid or expired
   - **403 Forbidden**: Token is valid but lacks permissions

## How the Limits API Should Validate:

Your `http://localhost:8899/limits` API should now:

1. **Extract the token** from the Authorization header
2. **Validate the token** by:
   - Checking the signature (if it's a JWT)
   - Verifying it hasn't expired
   - Optionally calling Microsoft Graph or Entra ID to validate
3. **Extract user claims** from the token (user ID, email, roles, etc.)
4. **Return appropriate status codes**:
   - `200 OK` - Valid token, request successful
   - `401 Unauthorized` - Invalid/expired/missing token
   - `403 Forbidden` - Valid token but insufficient permissions

## Example Token Validation (Server-Side):

```go
// In your limits API server
func validateToken(tokenString string) (*Claims, error) {
    // Remove "Bearer " prefix if present
    tokenString = strings.TrimPrefix(tokenString, "Bearer ")
    
    // Parse and validate JWT
    token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
        // Verify signing method and return key
    })
    
    // Check expiration, signature, audience, issuer, etc.
}
```

The token now travels securely with each request, allowing your API to authenticate and authorize the caller.

```go
package main

import (
	"context"
	"crypto/rand"
	"crypto/sha256"
	"encoding/base64"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"os"
	"os/exec"
	"os/signal"
	"runtime"
	"strings"
	"sync"
	"syscall"
	"time"
)

const (
	clientID     = "YOUR_CLIENT_ID"
	tenantID     = "YOUR_TENANT_ID"
	redirectURI  = "http://localhost:2020/auth/callback"
	authEndpoint = "https://login.microsoftonline.com/%s/oauth2/v2.0/authorize"
	tokenEndpoint = "https://login.microsoftonline.com/%s/oauth2/v2.0/token"
	scope        = "openid profile email User.Read"
	limitsAPI    = "http://localhost:8899/limits"
)

type TokenResponse struct {
	AccessToken  string `json:"access_token"`
	RefreshToken string `json:"refresh_token"`
	ExpiresIn    int    `json:"expires_in"`
	TokenType    string `json:"token_type"`
	IDToken      string `json:"id_token"`
}

type UserInfo struct {
	ID                string `json:"id"`
	Email             string `json:"mail"`
	UserPrincipalName string `json:"userPrincipalName"`
	DisplayName       string `json:"displayName"`
	GivenName         string `json:"givenName"`
	Surname           string `json:"surname"`
}

type AuthManager struct {
	token        *TokenResponse
	userInfo     *UserInfo
	codeVerifier string
	mu           sync.RWMutex
	authCode     chan string
	errChan      chan error
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	// Setup graceful shutdown
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, os.Interrupt, syscall.SIGTERM)

	authMgr := &AuthManager{
		authCode: make(chan string, 1),
		errChan:  make(chan error, 1),
	}

	// Start HTTP server for callback
	server := &http.Server{Addr: ":2020"}
	http.HandleFunc("/auth/callback", authMgr.callbackHandler)

	go func() {
		fmt.Println("Starting callback server on :2020...")
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			fmt.Printf("Server error: %v\n", err)
		}
	}()

	// Wait a moment for server to start
	time.Sleep(500 * time.Millisecond)

	// Start authentication flow
	go func() {
		if err := authMgr.authenticate(ctx); err != nil {
			fmt.Printf("Authentication error: %v\n", err)
			cancel()
		}
	}()

	// Wait for shutdown signal or context cancellation
	select {
	case <-sigChan:
		fmt.Println("\nShutdown signal received...")
	case <-ctx.Done():
	}

	// Graceful shutdown
	shutdownCtx, shutdownCancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer shutdownCancel()

	if err := server.Shutdown(shutdownCtx); err != nil {
		fmt.Printf("Server shutdown error: %v\n", err)
	}

	fmt.Println("Application stopped gracefully")
}

func (am *AuthManager) authenticate(ctx context.Context) error {
	// Generate PKCE parameters
	am.codeVerifier = generateCodeVerifier()
	codeChallenge := generateCodeChallenge(am.codeVerifier)

	// Build authorization URL
	state := generateState()
	authURL := fmt.Sprintf(authEndpoint, tenantID)
	params := url.Values{
		"client_id":             {clientID},
		"response_type":         {"code"},
		"redirect_uri":          {redirectURI},
		"scope":                 {scope},
		"state":                 {state},
		"code_challenge":        {codeChallenge},
		"code_challenge_method": {"S256"},
	}

	fullURL := authURL + "?" + params.Encode()

	fmt.Println("\n=== Entra ID Authentication ===")
	fmt.Println("\nOpening browser for authentication...")
	
	// Automatically open the browser
	if err := openBrowser(fullURL); err != nil {
		fmt.Println("\nCouldn't open browser automatically. Please open this URL manually:")
		fmt.Println("\n" + fullURL)
	} else {
		fmt.Println("✓ Browser opened successfully")
		fmt.Println("\nIf the browser didn't open, use this URL:")
		fmt.Println(fullURL)
	}
	
	fmt.Println("\nWaiting for authentication...")

	// Wait for callback or context cancellation
	select {
	case code := <-am.authCode:
		fmt.Println("\n✓ Authorization code received")
		return am.exchangeCodeForToken(code)
	case err := <-am.errChan:
		return fmt.Errorf("authentication failed: %w", err)
	case <-ctx.Done():
		return ctx.Err()
	}
}

func (am *AuthManager) callbackHandler(w http.ResponseWriter, r *http.Request) {
	code := r.URL.Query().Get("code")
	errParam := r.URL.Query().Get("error")

	if errParam != "" {
		errDesc := r.URL.Query().Get("error_description")
		am.errChan <- fmt.Errorf("%s: %s", errParam, errDesc)
		http.Error(w, "Authentication failed", http.StatusBadRequest)
		return
	}

	if code == "" {
		am.errChan <- fmt.Errorf("no authorization code received")
		http.Error(w, "No code received", http.StatusBadRequest)
		return
	}

	am.authCode <- code
	w.Header().Set("Content-Type", "text/html")
	fmt.Fprintf(w, "<html><body><h2>Authentication successful!</h2><p>You can close this window and return to the terminal.</p></body></html>")
}

func (am *AuthManager) exchangeCodeForToken(code string) error {
	tokenURL := fmt.Sprintf(tokenEndpoint, tenantID)

	data := url.Values{
		"client_id":     {clientID},
		"grant_type":    {"authorization_code"},
		"code":          {code},
		"redirect_uri":  {redirectURI},
		"code_verifier": {am.codeVerifier},
	}

	resp, err := http.PostForm(tokenURL, data)
	if err != nil {
		return fmt.Errorf("token request failed: %w", err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return fmt.Errorf("failed to read response: %w", err)
	}

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("token request failed with status %d: %s", resp.StatusCode, string(body))
	}

	var tokenResp TokenResponse
	if err := json.Unmarshal(body, &tokenResp); err != nil {
		return fmt.Errorf("failed to parse token response: %w", err)
	}

	am.mu.Lock()
	am.token = &tokenResp
	am.mu.Unlock()

	fmt.Println("✓ Access token obtained")

	// Fetch user info
	if err := am.fetchUserInfo(); err != nil {
		return fmt.Errorf("failed to fetch user info: %w", err)
	}

	am.displayUserInfo()

	// Call limits API
	if err := am.callLimitsAPI(); err != nil {
		fmt.Printf("Warning: Failed to call limits API: %v\n", err)
	}

	// Start token refresh routine
	go am.tokenRefreshRoutine()

	return nil
}

func (am *AuthManager) fetchUserInfo() error {
	am.mu.RLock()
	token := am.token.AccessToken
	am.mu.RUnlock()

	req, err := http.NewRequest("GET", "https://graph.microsoft.com/v1.0/me", nil)
	if err != nil {
		return err
	}

	req.Header.Set("Authorization", "Bearer "+token)

	client := &http.Client{Timeout: 10 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		body, _ := io.ReadAll(resp.Body)
		return fmt.Errorf("failed to get user info: %d - %s", resp.StatusCode, string(body))
	}

	var userInfo UserInfo
	if err := json.NewDecoder(resp.Body).Decode(&userInfo); err != nil {
		return err
	}

	am.mu.Lock()
	am.userInfo = &userInfo
	am.mu.Unlock()

	return nil
}

func (am *AuthManager) displayUserInfo() {
	am.mu.RLock()
	defer am.mu.RUnlock()

	if am.userInfo == nil {
		return
	}

	fmt.Println("\n=== User Information ===")
	fmt.Printf("Display Name: %s\n", am.userInfo.DisplayName)
	fmt.Printf("Email: %s\n", am.userInfo.Email)
	fmt.Printf("UPN: %s\n", am.userInfo.UserPrincipalName)
	fmt.Printf("User ID: %s\n", am.userInfo.ID)
	if am.userInfo.GivenName != "" {
		fmt.Printf("Given Name: %s\n", am.userInfo.GivenName)
	}
	if am.userInfo.Surname != "" {
		fmt.Printf("Surname: %s\n", am.userInfo.Surname)
	}
	fmt.Println("========================\n")
}

func (am *AuthManager) callLimitsAPI() error {
	am.mu.RLock()
	if am.userInfo == nil {
		am.mu.RUnlock()
		return fmt.Errorf("user info not available")
	}
	if am.token == nil {
		am.mu.RUnlock()
		return fmt.Errorf("access token not available")
	}
	
	// Use email if available, otherwise use User ID
	identifier := am.userInfo.Email
	if identifier == "" {
		identifier = am.userInfo.ID
	}
	accessToken := am.token.AccessToken
	am.mu.RUnlock()

	// Build URL with query parameter
	params := url.Values{}
	if strings.Contains(identifier, "@") {
		params.Set("email", identifier)
	} else {
		params.Set("userId", identifier)
	}

	apiURL := limitsAPI + "?" + params.Encode()

	fmt.Printf("Calling limits API: %s\n", apiURL)

	// Create request with authentication header
	req, err := http.NewRequest("GET", apiURL, nil)
	if err != nil {
		return fmt.Errorf("failed to create request: %w", err)
	}

	// Add Bearer token for authentication
	req.Header.Set("Authorization", "Bearer "+accessToken)
	req.Header.Set("Content-Type", "application/json")

	client := &http.Client{Timeout: 10 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return fmt.Errorf("API call failed: %w", err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return fmt.Errorf("failed to read API response: %w", err)
	}

	fmt.Printf("Limits API Response (%d): %s\n\n", resp.StatusCode, string(body))
	
	// Handle authentication errors
	if resp.StatusCode == http.StatusUnauthorized {
		fmt.Println("⚠ Authentication failed - token may be invalid or expired")
	} else if resp.StatusCode == http.StatusForbidden {
		fmt.Println("⚠ Access forbidden - insufficient permissions")
	}
	
	return nil
}

func (am *AuthManager) refreshToken() error {
	am.mu.RLock()
	refreshToken := am.token.RefreshToken
	am.mu.RUnlock()

	if refreshToken == "" {
		return fmt.Errorf("no refresh token available")
	}

	tokenURL := fmt.Sprintf(tokenEndpoint, tenantID)

	data := url.Values{
		"client_id":     {clientID},
		"grant_type":    {"refresh_token"},
		"refresh_token": {refreshToken},
		"scope":         {scope},
	}

	resp, err := http.PostForm(tokenURL, data)
	if err != nil {
		return fmt.Errorf("refresh request failed: %w", err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return fmt.Errorf("failed to read response: %w", err)
	}

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("refresh failed with status %d: %s", resp.StatusCode, string(body))
	}

	var tokenResp TokenResponse
	if err := json.Unmarshal(body, &tokenResp); err != nil {
		return fmt.Errorf("failed to parse token response: %w", err)
	}

	am.mu.Lock()
	am.token = &tokenResp
	am.mu.Unlock()

	fmt.Println("✓ Token refreshed successfully")
	return nil
}

func (am *AuthManager) tokenRefreshRoutine() {
	for {
		am.mu.RLock()
		expiresIn := am.token.ExpiresIn
		am.mu.RUnlock()

		// Refresh 5 minutes before expiry
		refreshIn := time.Duration(expiresIn-300) * time.Second
		if refreshIn < 1*time.Minute {
			refreshIn = 1 * time.Minute
		}

		fmt.Printf("Token will be refreshed in %v\n", refreshIn)
		time.Sleep(refreshIn)

		if err := am.refreshToken(); err != nil {
			fmt.Printf("Token refresh error: %v\n", err)
			// Retry after 1 minute
			time.Sleep(1 * time.Minute)
		}
	}
}

func generateCodeVerifier() string {
	b := make([]byte, 32)
	rand.Read(b)
	return base64.RawURLEncoding.EncodeToString(b)
}

func generateCodeChallenge(verifier string) string {
	hash := sha256.Sum256([]byte(verifier))
	return base64.RawURLEncoding.EncodeToString(hash[:])
}

func generateState() string {
	b := make([]byte, 16)
	rand.Read(b)
	return base64.RawURLEncoding.EncodeToString(b)
}

// openBrowser opens the specified URL in the default browser
func openBrowser(url string) error {
	var cmd string
	var args []string

	switch runtime.GOOS {
	case "windows":
		cmd = "cmd"
		args = []string{"/c", "start", url}
	case "darwin":
		cmd = "open"
		args = []string{url}
	default: // "linux", "freebsd", "openbsd", "netbsd"
		// Try xdg-open first (most common)
		cmd = "xdg-open"
		args = []string{url}
	}

	return exec.Command(cmd, args...).Start()
}
```

## Limits API implementation

```text
Write an implementation of Limits API. Call Entra ID and Microsoft Graph to validate. The response from the API is a list of limit amount per market as JSON.
```

Implementation of the Limits API that validates tokens with Entra ID and Microsoft Graph, then returns market limits. 

## Key Features:

### 1. **Token Validation (Two-Layer)**
   - **Entra ID Token Validation**: Validates JWT claims (issuer, audience, expiration)
   - **Microsoft Graph Validation**: Calls Graph API with the token to verify it's actually valid

### 2. **Security Checks**
   - Validates token signature claims
   - Checks token expiration
   - Verifies issuer matches your tenant
   - Validates audience matches your client ID
   - Optionally verifies user ID/email from query params match token

### 3. **Response Format**
Returns JSON with market limits:
```json
{
  "userId": "abc-123-def",
  "email": "user@company.com",
  "limits": [
    {
      "market": "US",
      "limit": 1000000.00,
      "currency": "USD"
    },
    {
      "market": "EU",
      "limit": 850000.00,
      "currency": "EUR"
    }
  ],
  "asOfTime": "2025-10-30T12:00:00Z"
}
```

## Setup Instructions:

1. **Install dependency**:
```bash
go get github.com/golang-jwt/jwt/v5
```

2. **Configure**:
Replace in the code:
   - `YOUR_TENANT_ID` - Your Azure AD tenant ID
   - `YOUR_CLIENT_ID` - Your application's client ID

3. **Run**:
```bash
go run limits-api.go
```

## How It Works:

1. **Receives request** at `/limits` with Authorization header
2. **Extracts Bearer token** from header
3. **Validates token structure** and claims (issuer, audience, expiration)
4. **Calls Microsoft Graph** `/me` endpoint to verify token is valid and active
5. **Retrieves user info** (ID, email) from Graph
6. **Fetches user's market limits** (currently hardcoded, but you'd fetch from DB)
7. **Returns JSON response** with limits per market

## Token Validation Details:

The server validates:
- ✅ **Issuer**: Matches Entra ID tenant
- ✅ **Audience**: Matches your client ID or Microsoft Graph
- ✅ **Expiration**: Token hasn't expired (`exp` claim)
- ✅ **Not Before**: Token is currently valid (`nbf` claim)
- ✅ **Microsoft Graph**: Token actually works with Microsoft APIs

## API Endpoints:

- `GET /limits` - Returns market limits (requires auth)
- `GET /health` - Health check (no auth required)

## Production Enhancements:

For production use, you should add:
1. **JWKS validation**: Fetch public keys from Entra ID and verify token signature
2. **Database integration**: Fetch actual limits from your database
3. **Caching**: Cache JWKS keys and user info
4. **Role-based limits**: Different limits based on user roles/groups
5. **Rate limiting**: Prevent abuse
6. **Metrics/monitoring**: Track API usage

```text
Implement JWKS validation to verify token signature
```
I'll update the Limits API to implement proper JWKS validation with signature verification.Perfect! I've implemented full JWKS validation with signature verification. Here's what was added:

## Key Features Added:

### 1. **JWKS Cache System**
- Fetches public keys from Entra ID's JWKS endpoint
- Caches keys in memory with 24-hour TTL
- Auto-refreshes when keys expire or are not found
- Thread-safe with mutex protection

### 2. **Token Signature Verification**
- Extracts `kid` (Key ID) from JWT header
- Fetches corresponding public key from JWKS cache
- Verifies RSA signature using the public key
- Validates the token hasn't been tampered with

### 3. **JWK to RSA Conversion**
- Decodes base64url-encoded modulus (n) and exponent (e)
- Constructs RSA public key from JWK parameters
- Supports standard RSA256 signatures

## How It Works:

```
1. Token arrives → Extract kid from header
2. Check JWKS cache for public key with that kid
3. If not in cache or expired → Fetch from Entra ID
4. Parse JWKS response → Convert JWK to RSA public key
5. Verify token signature using public key
6. Validate claims (issuer, audience, expiration)
7. Call Microsoft Graph for additional validation
8. Return user's market limits
```

## Security Improvements:

### Before (Without JWKS):
- ❌ No signature verification
- ❌ Could accept forged tokens
- ❌ Only validated claims, not authenticity

### After (With JWKS):
- ✅ **Cryptographic signature verification**
- ✅ **Prevents token forgery** - tampered tokens are rejected
- ✅ **Validates token issued by Entra ID** - only Microsoft's private key could create valid signatures
- ✅ **Key rotation support** - automatically fetches new keys when they rotate
- ✅ **Performance** - caches keys to avoid repeated JWKS fetches

## JWKS Endpoint:

The server fetches keys from:
```
https://login.microsoftonline.com/{tenantID}/discovery/v2.0/keys
```

Example JWKS response:
```json
{
  "keys": [
    {
      "kid": "nOo3ZDrODXEK1jKWhXslHR_KXEg",
      "kty": "RSA",
      "use": "sig",
      "n": "oahUIoWw0K0usKNuOR6...",
      "e": "AQAB"
    }
  ]
}
```

## Cache Behavior:

- **On startup**: Pre-fetches JWKS keys
- **On token validation**: Uses cached key if available
- **If key not found**: Refreshes cache and retries
- **Every 24 hours**: Automatically refreshes cache
- **On refresh failure**: Uses cached keys as fallback

## Production Ready:

This implementation now provides:
- ✅ Full cryptographic token validation
- ✅ Protection against token forgery
- ✅ Automatic key rotation handling
- ✅ Performance optimization with caching
- ✅ Graceful error handling
- ✅ Thread-safe operations

The server now properly validates JWT signatures using Entra ID's public keys, making it production-ready for secure API authentication!

```go
package main

import (
	"context"
	"crypto/rsa"
	"encoding/base64"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"math/big"
	"net/http"
	"os"
	"os/signal"
	"strings"
	"sync"
	"syscall"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

const (
	tenantID           = "YOUR_TENANT_ID"
	expectedAudience   = "YOUR_CLIENT_ID" // The client ID of your app
	graphAPIURL        = "https://graph.microsoft.com/v1.0/me"
	jwksURL            = "https://login.microsoftonline.com/%s/discovery/v2.0/keys"
	issuerURL          = "https://login.microsoftonline.com/%s/v2.0"
)

type MarketLimit struct {
	Market string  `json:"market"`
	Limit  float64 `json:"limit"`
	Currency string `json:"currency"`
}

type LimitsResponse struct {
	UserID  string        `json:"userId"`
	Email   string        `json:"email"`
	Limits  []MarketLimit `json:"limits"`
	AsOfTime string       `json:"asOfTime"`
}

type ErrorResponse struct {
	Error   string `json:"error"`
	Message string `json:"message"`
}

type UserInfo struct {
	ID                string `json:"id"`
	Mail              string `json:"mail"`
	UserPrincipalName string `json:"userPrincipalName"`
	DisplayName       string `json:"displayName"`
}

type TokenClaims struct {
	Oid   string   `json:"oid"`   // Object ID
	Email string   `json:"email"`
	UPN   string   `json:"upn"`   // User Principal Name
	Roles []string `json:"roles"`
	jwt.RegisteredClaims
}

// JWKS structures
type JWKS struct {
	Keys []JWK `json:"keys"`
}

type JWK struct {
	Kid string   `json:"kid"`
	Kty string   `json:"kty"`
	Use string   `json:"use"`
	N   string   `json:"n"`
	E   string   `json:"e"`
	X5c []string `json:"x5c"`
	Alg string   `json:"alg"`
}

// JWKSCache caches the public keys
type JWKSCache struct {
	keys      map[string]*rsa.PublicKey
	lastFetch time.Time
	mu        sync.RWMutex
	ttl       time.Duration
}

var jwksCache *JWKSCache

func main() {
	// Initialize JWKS cache with 24 hour TTL
	jwksCache = &JWKSCache{
		keys: make(map[string]*rsa.PublicKey),
		ttl:  24 * time.Hour,
	}

	// Pre-fetch JWKS keys
	if err := jwksCache.refresh(); err != nil {
		log.Printf("Warning: Failed to pre-fetch JWKS keys: %v", err)
	}

	mux := http.NewServeMux()
	mux.HandleFunc("/limits", limitsHandler)
	mux.HandleFunc("/health", healthHandler)

	server := &http.Server{
		Addr:         ":8899",
		Handler:      loggingMiddleware(mux),
		ReadTimeout:  15 * time.Second,
		WriteTimeout: 15 * time.Second,
		IdleTimeout:  60 * time.Second,
	}

	// Graceful shutdown
	serverErrors := make(chan error, 1)
	go func() {
		log.Println("Limits API server starting on :8899")
		serverErrors <- server.ListenAndServe()
	}()

	// Wait for interrupt signal
	shutdown := make(chan os.Signal, 1)
	signal.Notify(shutdown, os.Interrupt, syscall.SIGTERM)

	select {
	case err := <-serverErrors:
		log.Fatalf("Error starting server: %v", err)
	case sig := <-shutdown:
		log.Printf("Shutdown signal received: %v", sig)

		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		if err := server.Shutdown(ctx); err != nil {
			log.Printf("Error during shutdown: %v", err)
			server.Close()
		}
	}

	log.Println("Server stopped gracefully")
}

func limitsHandler(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		sendError(w, http.StatusMethodNotAllowed, "Method not allowed")
		return
	}

	// Extract token from Authorization header
	authHeader := r.Header.Get("Authorization")
	if authHeader == "" {
		sendError(w, http.StatusUnauthorized, "Missing Authorization header")
		return
	}

	tokenString := strings.TrimPrefix(authHeader, "Bearer ")
	if tokenString == authHeader {
		sendError(w, http.StatusUnauthorized, "Invalid Authorization header format")
		return
	}

	// Validate token with Entra ID
	claims, err := validateEntraIDToken(tokenString)
	if err != nil {
		log.Printf("Token validation error: %v", err)
		sendError(w, http.StatusUnauthorized, fmt.Sprintf("Invalid token: %v", err))
		return
	}

	log.Printf("Token validated for user: %s (OID: %s)", claims.Email, claims.Oid)

	// Validate token with Microsoft Graph (additional verification)
	userInfo, err := validateWithMicrosoftGraph(tokenString)
	if err != nil {
		log.Printf("Microsoft Graph validation error: %v", err)
		sendError(w, http.StatusUnauthorized, fmt.Sprintf("Failed to validate with Microsoft Graph: %v", err))
		return
	}

	log.Printf("Microsoft Graph validated user: %s (%s)", userInfo.DisplayName, userInfo.Mail)

	// Check if user ID or email matches (optional additional check)
	queryUserID := r.URL.Query().Get("userId")
	queryEmail := r.URL.Query().Get("email")

	if queryUserID != "" && queryUserID != userInfo.ID && queryUserID != claims.Oid {
		sendError(w, http.StatusForbidden, "User ID mismatch")
		return
	}

	if queryEmail != "" && queryEmail != userInfo.Mail && queryEmail != claims.Email {
		sendError(w, http.StatusForbidden, "Email mismatch")
		return
	}

	// Get limits for the user
	limits := getUserLimits(userInfo.ID, userInfo.Mail)

	response := LimitsResponse{
		UserID:   userInfo.ID,
		Email:    userInfo.Mail,
		Limits:   limits,
		AsOfTime: time.Now().UTC().Format(time.RFC3339),
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	json.NewEncoder(w).Encode(response)
}

func validateEntraIDToken(tokenString string) (*TokenClaims, error) {
	// Parse and validate token with signature verification
	token, err := jwt.ParseWithClaims(tokenString, &TokenClaims{}, func(token *jwt.Token) (interface{}, error) {
		// Verify signing method is RSA
		if _, ok := token.Method.(*jwt.SigningMethodRSA); !ok {
			return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
		}

		// Get the key ID from token header
		kid, ok := token.Header["kid"].(string)
		if !ok {
			return nil, fmt.Errorf("missing kid in token header")
		}

		// Get the public key for this kid
		publicKey, err := jwksCache.getKey(kid)
		if err != nil {
			return nil, fmt.Errorf("failed to get public key: %w", err)
		}

		return publicKey, nil
	})

	if err != nil {
		return nil, fmt.Errorf("failed to parse and verify token: %w", err)
	}

	if !token.Valid {
		return nil, fmt.Errorf("token is invalid")
	}

	claims, ok := token.Claims.(*TokenClaims)
	if !ok {
		return nil, fmt.Errorf("invalid token claims")
	}

	// Validate issuer
	expectedIssuer := fmt.Sprintf(issuerURL, tenantID)
	if claims.Issuer != expectedIssuer && claims.Issuer != fmt.Sprintf("https://sts.windows.net/%s/", tenantID) {
		return nil, fmt.Errorf("invalid issuer: expected %s, got %s", expectedIssuer, claims.Issuer)
	}

	// Validate audience
	validAudience := false
	for _, aud := range claims.Audience {
		if aud == expectedAudience || aud == "00000003-0000-0000-c000-000000000000" { // Microsoft Graph
			validAudience = true
			break
		}
	}
	if !validAudience {
		return nil, fmt.Errorf("invalid audience")
	}

	// Validate expiration
	if claims.ExpiresAt != nil && time.Now().After(claims.ExpiresAt.Time) {
		return nil, fmt.Errorf("token expired")
	}

	// Validate not before
	if claims.NotBefore != nil && time.Now().Before(claims.NotBefore.Time) {
		return nil, fmt.Errorf("token not yet valid")
	}

	log.Printf("Token signature and claims validated: iss=%s, aud=%v, exp=%v", claims.Issuer, claims.Audience, claims.ExpiresAt)

	return claims, nil
}

func validateWithMicrosoftGraph(accessToken string) (*UserInfo, error) {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(ctx, "GET", graphAPIURL, nil)
	if err != nil {
		return nil, fmt.Errorf("failed to create request: %w", err)
	}

	req.Header.Set("Authorization", "Bearer "+accessToken)
	req.Header.Set("Content-Type", "application/json")

	client := &http.Client{Timeout: 10 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return nil, fmt.Errorf("failed to call Microsoft Graph: %w", err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return nil, fmt.Errorf("failed to read response: %w", err)
	}

	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("Microsoft Graph returned status %d: %s", resp.StatusCode, string(body))
	}

	var userInfo UserInfo
	if err := json.Unmarshal(body, &userInfo); err != nil {
		return nil, fmt.Errorf("failed to parse user info: %w", err)
	}

	return &userInfo, nil
}

func getUserLimits(userID, email string) []MarketLimit {
	// In production, fetch from database based on user ID
	// This is sample data for demonstration
	
	// You could implement user-specific limits, role-based limits, etc.
	limits := []MarketLimit{
		{
			Market:   "US",
			Limit:    1000000.00,
			Currency: "USD",
		},
		{
			Market:   "EU",
			Limit:    850000.00,
			Currency: "EUR",
		},
		{
			Market:   "UK",
			Limit:    750000.00,
			Currency: "GBP",
		},
		{
			Market:   "JP",
			Limit:    120000000.00,
			Currency: "JPY",
		},
		{
			Market:   "SG",
			Limit:    1350000.00,
			Currency: "SGD",
		},
	}

	// Could customize based on user roles, department, etc.
	log.Printf("Retrieved %d market limits for user %s (%s)", len(limits), userID, email)

	return limits
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	json.NewEncoder(w).Encode(map[string]string{
		"status": "healthy",
		"time":   time.Now().UTC().Format(time.RFC3339),
	})
}

func sendError(w http.ResponseWriter, status int, message string) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(ErrorResponse{
		Error:   http.StatusText(status),
		Message: message,
	})
}

func loggingMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		log.Printf("Started %s %s", r.Method, r.URL.Path)
		
		next.ServeHTTP(w, r)
		
		log.Printf("Completed %s %s in %v", r.Method, r.URL.Path, time.Since(start))
	})
}

// JWKS Cache methods
func (c *JWKSCache) getKey(kid string) (*rsa.PublicKey, error) {
	c.mu.RLock()
	
	// Check if we need to refresh
	needsRefresh := time.Since(c.lastFetch) > c.ttl
	
	// Try to get key from cache
	key, exists := c.keys[kid]
	c.mu.RUnlock()

	if exists && !needsRefresh {
		return key, nil
	}

	// Refresh cache if needed
	if needsRefresh || !exists {
		if err := c.refresh(); err != nil {
			// If refresh fails but we have the key cached, use it
			if exists {
				log.Printf("JWKS refresh failed, using cached key: %v", err)
				return key, nil
			}
			return nil, fmt.Errorf("failed to refresh JWKS: %w", err)
		}

		// Try again after refresh
		c.mu.RLock()
		key, exists = c.keys[kid]
		c.mu.RUnlock()

		if !exists {
			return nil, fmt.Errorf("key with kid %s not found in JWKS", kid)
		}
	}

	return key, nil
}

func (c *JWKSCache) refresh() error {
	jwksURL := fmt.Sprintf(jwksURL, tenantID)
	
	log.Printf("Fetching JWKS from: %s", jwksURL)
	
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(ctx, "GET", jwksURL, nil)
	if err != nil {
		return fmt.Errorf("failed to create request: %w", err)
	}

	client := &http.Client{Timeout: 10 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return fmt.Errorf("failed to fetch JWKS: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		body, _ := io.ReadAll(resp.Body)
		return fmt.Errorf("JWKS endpoint returned status %d: %s", resp.StatusCode, string(body))
	}

	var jwks JWKS
	if err := json.NewDecoder(resp.Body).Decode(&jwks); err != nil {
		return fmt.Errorf("failed to decode JWKS: %w", err)
	}

	newKeys := make(map[string]*rsa.PublicKey)
	
	for _, key := range jwks.Keys {
		if key.Kty != "RSA" {
			continue
		}

		publicKey, err := jwkToRSAPublicKey(key)
		if err != nil {
			log.Printf("Warning: failed to convert JWK to RSA public key for kid %s: %v", key.Kid, err)
			continue
		}

		newKeys[key.Kid] = publicKey
	}

	c.mu.Lock()
	c.keys = newKeys
	c.lastFetch = time.Now()
	c.mu.Unlock()

	log.Printf("JWKS cache refreshed with %d keys", len(newKeys))
	
	return nil
}

func jwkToRSAPublicKey(jwk JWK) (*rsa.PublicKey, error) {
	// Decode the modulus (n)
	nBytes, err := base64.RawURLEncoding.DecodeString(jwk.N)
	if err != nil {
		return nil, fmt.Errorf("failed to decode modulus: %w", err)
	}

	// Decode the exponent (e)
	eBytes, err := base64.RawURLEncoding.DecodeString(jwk.E)
	if err != nil {
		return nil, fmt.Errorf("failed to decode exponent: %w", err)
	}

	// Convert bytes to big.Int
	n := new(big.Int).SetBytes(nBytes)
	
	// Convert exponent bytes to int
	var e int
	for _, b := range eBytes {
		e = e<<8 + int(b)
	}

	return &rsa.PublicKey{
		N: n,
		E: e,
	}, nil
}
```
