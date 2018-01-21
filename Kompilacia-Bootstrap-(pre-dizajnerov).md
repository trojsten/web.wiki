# Ako kompilovať CSS

## Prerekvizity

1. Clone-nutý trojsteb web repozitár

## Ktoré súbory

Štýly sa nachádzajú hlavne v `~/web/design/bootstrap/base.less`

## Ako kompilovať

1. Nainštalujeme NVM - Node Version Manager
   ```bash
   curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
   ```
   Následne dáme source alebo reštartneme terminal.
2. Nainštalujeme Node.js
   ```bash
   nvm install v0.10.48
   ```
3. Presunieme sa do adresáru s bootstrapom
   ```bash
   ~/ $ cd web/design/bootstrap
   ```
4. Nainštalujeme dependancies
   ```bash
   ~/../bootstrap $ npm install
   ~/../bootstrap $ npm install -g grunt-cli
   ```
5. Skompilujeme
   ```bash
   ~/../bootstrap $ grunt dist
   ```

## Troubleshooting

Ak sa vyskytnú nejaké chyby, skontrolujeme, či máme správnu verziu Node.js - `node -v`
a ak máme správnu, tak skúsime ešte vykonať

```bash
~/web/design/bootstrap $ rm -rf node_modules
~/web/design/bootstrap $ npm install
```
