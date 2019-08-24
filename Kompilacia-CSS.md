# Ako kompilovať CSS

## Prerekvizity

1. Clone-nutý trojsteb web repozitár

## Ako kompilovať

1. Nainštalujeme NVM - [Node Version Manager](https://github.com/nvm-sh/nvm)
   Následne reštartneme terminal.
2. Nainštalujeme Node.js
   ```bash
   cd css
   nvm install
   nvm use
   ```
3. Nainštalujeme dependancies
   ```bash
   npm install
   ```
5. Skompilujeme
   ```bash
   npm run build
   ```
   Ak chceme kontinuálne buildovať, máme na to
   ```bash
   npm run watch   
   ```
