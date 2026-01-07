# JWT RS256 Validation & Debugging Guide (Go)

This document contains the implementation for cached JWKS validation and the diagnostic tools required to resolve `crypto/rsa: verification error`.

## 1. Production Implementation (Cached JWKS)
Using `github.com/golang-jwt/jwt/v5` and `github.com/lestrrat-go/jwx/v2`.

```go
package main

import (
	"context"
	"fmt"
	"time"

	"[github.com/golang-jwt/jwt/v5](https://github.com/golang-jwt/jwt/v5)"
	"[github.com/lestrrat-go/jwx/v2/jwk](https://github.com/lestrrat-go/jwx/v2/jwk)"
)

type JWKSValidator struct {
	jwksURL string
	cache   *jwk.Cache
}

func NewValidator(ctx context.Context, url string) (*JWKSValidator, error) {
	c := jwk.NewCache(ctx)
	c.Register(url, jwk.WithMinRefreshInterval(15*time.Minute))
	return &JWKSValidator{jwksURL: url, cache: c}, nil
}

func (v *JWKSValidator) ValidateToken(ctx context.Context, tokenString string) (*jwt.Token, error) {
	return jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
		if _, ok := token.Method.(*jwt.SigningMethodRSA); !ok {
			return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
		}

		kid, _ := token.Header["kid"].(string)
		keyset, err := v.cache.Get(ctx, v.jwksURL)
		if err != nil {
			return nil, err
		}

		key, ok := keyset.LookupKeyID(kid)
		if !ok {
			return nil, fmt.Errorf("key %s not found", kid)
		}

		var rawKey interface{}
		key.Raw(&rawKey)
		return rawKey, nil
	})
}