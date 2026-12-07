# FINGER — Financeiro Gerenciador

Projeto acadêmico FIAP, fase 4. Tela única de visão geral financeira, com dados fictícios. HTML semântico, CSS personalizado e Tailwind CSS 4.1.10 compilado.

## Executar

Abra `index.html` em um navegador moderno. Não é necessário instalar dependências, iniciar servidor ou acessar a internet. Os arquivos CSS e o logo SVG são locais.

## Estrutura

- `index.html`: estrutura, conteúdo e classes utilitárias do Tailwind.
- `css/tailwind.css`: saída compilada do framework; incluída para execução offline.
- `css/style.css`: identidade visual, gráfico e estilos complementares.
- `assets/logo.svg`: marca provisória vetorial do FINGER.
- `src/input.css`: entrada opcional para recompilar o Tailwind.

## Recompilar (opcional, apenas para desenvolvimento)

Com Node.js instalado, execute na raiz:

```sh
npm install
npm run build
```

A interface é estática. O menu direciona às seções da mesma página. Não há integração bancária, persistência de dados ou JavaScript no navegador.
