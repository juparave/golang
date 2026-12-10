# Handling `config` in your app

Use [golbby.config](https://github.com/golobby/config)

    go get github.com/golobby/config/v3

Add [joho/godot](https://github.com/joho/godotenv)

    go get github.com/joho/godotenv

## Define a config struct with app parameters

```go
// AppConfig holds the application configuration
type AppConfig struct {
    Name         string
	UploadsPath  string `env:"UPLOADS_PATH"`
    Port         string
	Log          *mylogger.MyLogger
	PB           *pocketbase.PocketBase
	MailChan     chan interface{}
    Email struct {
        Host     string `env:"EMAIL_HOST"`
        Port     string `env:"EMAIL_ACCOUNT"`
        Account  string `env:"EMAIL_USER"`
        Password string `env:"EMAIL_PASSWORD"`
    }
}
```

## Use a .env file

You can define sensitive data in a local `.env` file not in repo for local
development

```bash
MAIL_HOST=smtp.server.com
MAIL_PORT=587
MAIL_ACCOUNT=user@server.com
MAIL_PASSWORD=secret
```

## Create a `config.json` file

This file must share `AppConfig` structure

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

	// load .env file if any
	err := godotenv.Load()
	if err != nil {
		// dont panic, not always necessary
		log.Println("no local .env file loaded")
	}

    // reads local `config.json` file
	jsonFeeder := feeder.Json{Path: "config.json"}
	envFeeder := feeder.Env{}

	c := lconfig.New()
	c.AddFeeder(jsonFeeder)
	c.AddFeeder(envFeeder)
	c.AddStruct(&myConfig)
	err = c.Feed()
	if err != nil {
		log.Println("Error parsing configuration")
		log.Println(err)
	}

	return &myConfig
}
```
