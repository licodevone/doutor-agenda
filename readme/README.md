# Projeto Doutor agenda

# Criando o projeto

```sh
$ npx create-next-app@15.3.2 doutor-agenda
```

![alt text](image.png)

## Extensões

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)

## Plugins

- Ajuda a ordenar as classes CSS, caso a gente coloque em ordem errada.

```sh
$ npm i -D prettier-plugin-tailwindcss@0.6.11 prettier@3.5.3
```

> https://www.npmjs.com/package/prettier-plugin-tailwindcss

![alt text](image-5.png)

- ajuda a ordenar os imports

```sh
$ npm i eslint-plugin-simple-import-sort@12.1.1
```

> https://www.npmjs.com/package/eslint-plugin-simple-import-sort

![alt text](image-6.png)

- Cancela algum erro do Eslint caso seja preciso, nesse caso vamos deixar sem

![alt text](image-7.png)

> https://eslint.org/docs/latest/use/configure/rules

![alt text](image-8.png)

```js
import { FlatCompat } from "@eslint/eslintrc";
import simpleImportSort from "eslint-plugin-simple-import-sort";
import { dirname } from "path";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

const compat = new FlatCompat({
  baseDirectory: __dirname,
});

const eslintConfig = [
  ...compat.extends("next/core-web-vitals", "next/typescript"),
  {
    plugins: {
      "simple-import-sort": simpleImportSort,
    },
    rules: {
      "simple-import-sort/imports": "error",
      "simple-import-sort/exports": "error",
    },
  },
];

export default eslintConfig;
```

- Correções automáticas inserindo a pasta .vscode, criar o arquivo settings.json e inserir os dados abaixo:

```js
{
  "eslint.workingDirectories": [
    {
      "mode": "auto"
    }
  ],
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}

```

![alt text](image-9.png)

## Requisitos funcionais

![alt text](image-10.png)

## Relacionamento entre tabelas do banco de dados

![alt text](image-11.png)

## Drizzle ORM e biblioteca do Postgres instalação

```sh
a$ npm i drizzle-orm@0.43.1 pg@8.15.6
```
![alt text](image-12.png)

```sh
a$ npm i drizzle-orm@0.43.1 pg@8.15.6
```

![alt text](image-13.png)

