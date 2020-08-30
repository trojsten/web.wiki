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

## Zmeny v Bootstrape
Pokial treba urobit zmeny v bootstrape samotnom, alebo zgenerovat bootstrap s novou temou, treba to urobit v zvlast repo:
https://github.com/trojsten/bootstrap/tree/trojsten
