---
title: "App Configuration"
parent: "Language Basics"
nav_order: 4
redirect_from:
  - /config.html
---

# App Configuration

Use [golobby/config](https://github.com/golobby/config) to merge a JSON file and environment variables into one struct.

    go get github.com/golobby/config/v3

Add [joho/godotenv](https://github.com/joho/godotenv) to load a local `.env` file during development.

    go get github.com/joho/godotenv

## Define a config struct with app parameters

```go
// AppConfig holds the application configuration
type AppConfig struct {
	Name        string
	UploadsPath string `env:"UPLOADS_PATH"`
	Port        int    `env:"PORT"`
	Log         *mylogger.MyLogger
	PB          *pocketbase.PocketBase
	MailChan    chan any
	Email       struct {
		Host     string `env:"EMAIL_HOST"`
		Port     int    `env:"EMAIL_PORT"`
		Account  string `env:"EMAIL_ACCOUNT"`
		Password string `env:"EMAIL_PASSWORD"`
	}
}
```

## Use a .env file

Keep sensitive values in a local `.env` file for development, and add it to
`.gitignore`. The variable names must match the `env` tags:

```bash
EMAIL_HOST=smtp.server.com
EMAIL_PORT=587
EMAIL_ACCOUNT=user@server.com
EMAIL_PASSWORD=secret
```

## Create a `config.json` file

Non-secret defaults. The keys must match the `AppConfig` field names:

```json
{
   "Name": "MyApp API",
   "UploadsPath": "./uploads",
   "Port": 8090
}
```

## Fill config struct

```go
// GetAppConfig gets config values from package config
func GetAppConfig() *AppConfig {
	myConfig := AppConfig{}

	// load .env file if any (it's optional, so don't panic)
	if err := godotenv.Load(); err != nil {
		log.Println("no local .env file loaded")
	}

	// config.json first, then env vars override it
	jsonFeeder := feeder.Json{Path: "config.json"}
	envFeeder := feeder.Env{}

	c := config.New()
	c.AddFeeder(jsonFeeder)
	c.AddFeeder(envFeeder)
	c.AddStruct(&myConfig)
	if err := c.Feed(); err != nil {
		log.Println("Error parsing configuration")
		log.Println(err)
	}

	return &myConfig
}
```
