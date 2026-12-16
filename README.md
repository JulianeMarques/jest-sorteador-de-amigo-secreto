# Sorteador de Amigo Secreto (Secret Santa Draw)

**Live demo:** https://jest-sorteador-de-amigo-secreto.vercel.app

A Portuguese-language Secret Santa app built with React and TypeScript to practice testing with Jest and React Testing Library. Add at least three participants and click **Iniciar brincadeira**. Each person can then select their name and click **Sortear** to see who they drew.

![Secret Santa setup screen with six fictional participants](screenshot.png)

## Run locally

Tested with Node.js 22 and npm 10.

```bash
git clone https://github.com/JulianeMarques/jest-sorteador-de-amigo-secreto.git
cd jest-sorteador-de-amigo-secreto
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Run the tests

```bash
npm test -- --watchAll=false
```
