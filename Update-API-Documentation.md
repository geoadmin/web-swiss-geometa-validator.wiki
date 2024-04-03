1. Update the `openapi.yaml` file
2. Run the following command to generate html from `openapi.yaml` (require npm to be installed)
```bash
npx @redocly/cli build-docs openapi.yaml -o web/browser/assets/api-doc.html
```
3. Move (override) the newly generated `redoc-static.html` file to `home/static/redoc-static.html`