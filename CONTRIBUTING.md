# Como contribuir para o site do NEETI

Este guia é para quem vai trabalhar no site pela primeira vez. Se algum passo falhar, não te preocupes: pergunta no grupo do departamento antes de tentares "resolver à força".

## 1. Preparar o computador (só uma vez)

Precisas de três programas:

- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/) (versão **LTS**)
- [Visual Studio Code](https://code.visualstudio.com/)

Cria também uma conta no [GitHub](https://github.com) e envia o teu *username* ao coordenador, que te convida para a organização `neeti-tecnico`. Aceita o convite que chega por email.

## 2. Descarregar o projeto (só uma vez)

Abre o terminal do VS Code (menu **Terminal → New Terminal**) numa pasta **fora do OneDrive** (o OneDrive estraga o Git) e corre:

```bash
git clone https://github.com/neeti-tecnico/neeti-website.git
cd neeti-website
npm install
```

Depois abre a pasta `neeti-website` no VS Code (**File → Open Folder**).

## 3. Ver o site a funcionar

```bash
npm run dev
```

Abre <http://localhost:3000> no browser. Sempre que gravares um ficheiro, a página atualiza sozinha. Para parar, carrega em `Ctrl + C` no terminal.

## 4. Fazer uma tarefa, passo a passo

Cada tarefa é uma *issue* no [quadro do projeto](https://github.com/neeti-tecnico/neeti-website/issues). Só trabalhas nas que te forem atribuídas.

1. **Atualiza o `main`:**
   ```bash
   git checkout main
   git pull
   ```
2. **Cria um branch** para a tua tarefa (um branch é uma cópia de trabalho, para não estragares o site):
   ```bash
   git checkout -b pagina-curso
   ```
   Usa um nome curto que diga o que estás a fazer.
3. **Faz as alterações** no VS Code e vai vendo o resultado em `localhost:3000`.
4. **Antes de acabar**, confirma que não há erros:
   ```bash
   npm run build
   ```
5. **Guarda e envia o trabalho:**
   ```bash
   git add .
   git commit -m "Redesenhar a página Curso"
   git push -u origin pagina-curso
   ```
6. **Abre um Pull Request:** o `git push` mostra um link; abre-o no browser, descreve em 2 ou 3 linhas o que fizeste e escreve `Closes #16` (com o número da tua issue) para a ligar. Junta uma captura de ecrã se mudaste o aspeto.
7. **Espera a revisão.** O coordenador pode pedir alterações. Quando for aprovado, é ele que faz o *merge*.

> ⚠️ Nunca faças `git push` diretamente para o `main`: o GitHub não deixa, e é por querermos que o site esteja sempre estável.

## 5. Regras de estilo (para o site ficar coerente)

- **Fonte:** só o Inter. Não adiciones outras fontes.
- **Cores:** usa as cores do tema em `src/app/globals.css` (`--digital-cyan`, `--plasma-magenta`, `--starlight`, `--tungsten-steel`, `--cosmic-void`). Não inventes cores novas.
- **Cartões:** reutiliza as classes `glass-card`, `glass-card-lift` e `link-more` (em `globals.css`) e o componente `SectionHeading` (em `src/components/section-heading.tsx`).
- **Títulos:** sem brilho atrás (sem `textShadow`). O único brilho do site é o logótipo NEETI do hero.
- **Texto:** em português de Portugal.
- **Imagens:** comprime-as antes de as pôr em `public/` (idealmente abaixo de 300 KB) e escreve sempre o texto alternativo (`alt`).
- **Dependências:** não instales pacotes novos (`npm install qualquer-coisa`) sem falar primeiro com o coordenador.

Para saber qual o ficheiro que tens de mexer, vê a tabela **"Onde mudar o conteúdo"** no [README](README.md).

## 6. Se algo correr mal

- **`npm run dev` dá erro:** corre `npm install` outra vez e tenta de novo.
- **O Git diz que tens alterações a impedir o `checkout`:** não apagues nada, pergunta.
- **Fizeste commit no branch errado (ou no `main`):** não faças `push`; pergunta no grupo.
- **Dúvidas de qualquer tipo:** escreve no grupo do departamento. Perguntar cedo poupa horas.
