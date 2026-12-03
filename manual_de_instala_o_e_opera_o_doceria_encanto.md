# 🍰 Doceria Encanto — Catálogo Digital com Pedido via WhatsApp

Landing page interativa para confeitaria/doceria com carrinho de compras em tempo real, persistência no navegador (`localStorage`), integração gratuita com **Google Sheets** para gerenciamento de produtos e checkout automatizado direto para o **WhatsApp** (`wa.me`).

---

## 📋 Índice
1. [Como Instalar e Rodar no VS Code](#1-como-instalar-e-rodar-no-vs-code)
2. [Configurando o Número do WhatsApp](#2-configurando-o-número-do-whatsapp)
3. [Configurando o Google Sheets (Banco de Dados Gratuito)](#3-configurando-o-google-sheets-banco-de-dados-gratuito)
4. [Manual de Operação para a Doceria (Cadastrar, Alterar e Excluir)](#4-manual-de-operação-para-a-doceria-cadastrar-alterar-e-excluir)
5. [Como Publicar o Site Gratuitamente](#5-como-publicar-o-site-gratuitamente)

---

## 1. Como Instalar e Rodar no VS Code

Este projeto utiliza **HTML5, Tailwind CSS (via CDN) e JavaScript puro** em um único arquivo, sem necessidade de instalar Node.js ou pacotes externos.

### Passo a passo:
1. Crie uma pasta no seu computador (ex: `doceria-encanto`).
2. Coloque o arquivo `index.html` e este `README.md` dentro dela.
3. Abra a pasta no **Visual Studio Code**.
4. Instale a extensão **Live Server** (caso ainda não tenha).
5. Clique com o botão direito dentro do arquivo `index.html` e selecione **"Open with Live Server"**.
   * *Alternativa:* Dê um duplo clique no arquivo `index.html` para abri-lo diretamente no navegador.

---

## 2. Configurando o Número do WhatsApp

No arquivo `index.html`, localize o bloco `const CONFIG = { ... }` dentro da tag `<script>` (próximo à linha 395):

```javascript
const CONFIG = {
  // Formato: 55 (DDI Brasil) + DDD + Número (apenas números, sem espaços ou traços)
  whatsappNumber: '5585999999999',

  // Cole aqui o link CSV gerado pelo Google Sheets
  googleSheetsCsvUrl: '',

  storageKey: 'doceria_encanto_cart_v1'
};
```

Substitua `'5585999999999'` pelo número oficial de atendimento da doceria.

---

## 3. Configurando o Google Sheets (Banco de Dados Gratuito)

Para que a equipe da doceria consiga cadastrar, alterar preços ou pausar produtos sem mexer no código, siga estes passos:

### Passo 1: Criar a planilha
1. Acesse [sheets.google.com](https://sheets.google.com) e crie uma nova planilha.
2. Na **Linha 1 (Cabeçalho)**, crie exatamente estas 8 colunas:

| id | nome | categoria | preco | descricao | imagem | selo | ativo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| bolo-1 | Bolo de Cenoura | Bolos | 54.90 | Massa fofinha com cobertura belga | https://link-da-foto.jpg | Mais Pedido | SIM |

> **Atenção aos formatos:**
> * **`id`**: Código único sem espaços (ex: `bolo-1`, `torta-limao`).
> * **`preco`**: Use ponto ou vírgula (ex: `54.90` ou `54,90`), sem o símbolo `R$`.
> * **`imagem`**: Link direto (URL) da foto do produto hospedada na internet.
> * **`selo`**: Etiqueta opcional no canto da foto (ex: `Mais Pedido`, `Novidade`, ou deixe em branco).
> * **`ativo`**: Escreva `SIM` para exibir no site ou `NAO` para ocultar temporariamente.

### Passo 2: Publicar a planilha na Web como CSV
1. No menu superior do Google Sheets, clique em **Arquivo** → **Compartilhar** → **Publicar na web**.
2. Na primeira caixa, selecione a aba específica da planilha (ex: `Página1`).
3. Na segunda caixa, mude de *"Página da Web"* para **"Valores separados por vírgula (.csv)"**.
4. Clique em **Publicar** e confirme.
5. Copie o link gerado (ele terminará com `output=csv`).

### Passo 3: Conectar ao `index.html`
Cole o link copiado dentro da propriedade `googleSheetsCsvUrl` no `index.html`:

```javascript
googleSheetsCsvUrl: 'https://docs.google.com/spreadsheets/d/e/2PACX-.../pub?gid=0&single=true&output=csv',
```

Salve o arquivo. A partir desse momento, o selo ao lado de *"Nosso Cardápio"* mudará para **Sincronizado com Planilha**.

---

## 4. Manual de Operação para a Doceria (Cadastrar, Alterar e Excluir)

Depois de configurada, a gestão do dia a dia é feita exclusivamente pelo celular ou computador usando o aplicativo **Planilhas Google**:

* **➕ Cadastrar um novo produto:**
  * Vá até a última linha preenchida da planilha, adicione uma nova linha com um `id` novo, preencha os dados e coloque `SIM` na coluna `ativo`.
* **✏️ Alterar preço, nome ou descrição:**
  * Clique na célula desejada, digite o novo valor e pressione Enter. O Google Sheets salva automaticamente.
* **⏸️ Pausar um produto esgotado (sem apagar):**
  * Mude a coluna `ativo` do produto de `SIM` para `NAO`. Ele some imediatamente do site, mas continua salvo na planilha para quando voltar ao estoque.
* **🗑️ Excluir definitivamente:**
  * Clique com o botão direito no número da linha na planilha e selecione **Excluir linha**.

> *Nota:* O Google Sheets costuma levar de **1 a 3 minutos** para atualizar o cache público do CSV após uma edição.

---

## 5. Como Publicar o Site Gratuitamente

Como o projeto não precisa de servidor back-end, você pode hospedá-lo gratuitamente em segundos:

1. **Vercel / Netlify (Drag & Drop):**
   * Crie uma conta gratuita no [Netlify](https://www.netlify.com/) ou [Vercel](https://vercel.com/).
   * Arraste a pasta do projeto contendo o `index.html` para a área de deploy.
   * Você receberá um link público com HTTPS (ex: `doceria-encanto.netlify.app`) pronto para colocar na bio do Instagram.
2. **GitHub Pages:**
   * Suba o repositório para o GitHub, acesse **Settings → Pages**, selecione a branch `main` e salve.