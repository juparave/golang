---
title: "HTTP Client"
parent: "Web Services"
nav_order: 2
redirect_from:
  - /http.html
---

# HTTP Client

Background: [How to make HTTP requests in Go](https://www.digitalocean.com/community/tutorials/how-to-make-http-requests-in-go).

{: .warning }
Don't use `http.DefaultClient` (or `http.Get`) for production calls: it has no
timeout. Create one client with a `Timeout` and reuse it.

```go
var httpClient = &http.Client{Timeout: 15 * time.Second}
```

## POST multipart/form-data

Ref: [golangbyexample: multipart form body](https://golangbyexample.com/http-mutipart-form-body-golang/)

```go
// HTTPPostForm posts payload to url as multipart/form-data
func HTTPPostForm(ctx context.Context, url string, payload map[string]string) (string, error) {
	body := &bytes.Buffer{}
	writer := multipart.NewWriter(body)

	for k, v := range payload {
		if err := writer.WriteField(k, v); err != nil {
			return "", fmt.Errorf("write field %q: %w", k, err)
		}
	}
	// Close writes the trailing boundary; do it before sending.
	if err := writer.Close(); err != nil {
		return "", err
	}

	req, err := http.NewRequestWithContext(ctx, http.MethodPost, url, body)
	if err != nil {
		return "", err
	}
	// Use the writer's content type: it includes the boundary value.
	req.Header.Set("Content-Type", writer.FormDataContentType())

	resp, err := httpClient.Do(req)
	if err != nil {
		return "", err // resp is nil here; don't touch resp.Body
	}
	defer resp.Body.Close()

	resBody, err := io.ReadAll(resp.Body) // io.ReadAll replaces ioutil.ReadAll
	if err != nil {
		return "", err
	}
	if resp.StatusCode >= 400 {
		return "", fmt.Errorf("POST %s: %s: %s", url, resp.Status, resBody)
	}
	return string(resBody), nil
}
```

## POST JSON

```go
func PostJSON(ctx context.Context, url string, in, out any) error {
	b, err := json.Marshal(in)
	if err != nil {
		return err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, url, bytes.NewReader(b))
	if err != nil {
		return err
	}
	req.Header.Set("Content-Type", "application/json")

	resp, err := httpClient.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	if resp.StatusCode >= 400 {
		return fmt.Errorf("POST %s: %s", url, resp.Status)
	}
	return json.NewDecoder(resp.Body).Decode(out)
}
```
