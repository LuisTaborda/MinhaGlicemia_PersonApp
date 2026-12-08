# Minha Glicemia — Hospedagem no GitHub Pages + Sincronização com Google Drive

Este guia documenta todo o passo a passo para hospedar o aplicativo gratuitamente no **GitHub Pages**, ativar a sincronização automática no arquivo **`minha-glicemia.json`** do seu **Google Drive** (compartilhado entre computador e celular) e resolver os erros mais comuns de permissão do Google.

---

## Passo 1: Publicar no GitHub Pages (2 minutos)

1. Acesse [github.com](https://github.com) e crie um novo repositório (ex.: `MinhaGlicemia_PersonApp`).
2. Faça o upload do arquivo **`index.html`** na raiz do repositório.
3. No repositório, vá em **Settings → Pages**.
4. Em **Build and deployment / Source**, selecione **Deploy from a branch**, escolha a branch **`main`** e a pasta **`/ (root)`**, depois clique em **Save**.
5. Aguarde ~1 minuto e copie o link gerado (exemplo: `https://seu-usuario.github.io/MinhaGlicemia_PersonApp/`).

> **Importante:** na configuração do Google Cloud abaixo, você usará **apenas o domínio raiz** (sem o nome do repositório e sem barra `/` no final), por exemplo: `https://seu-usuario.github.io`.

---

## Passo 2: Configurar o Projeto e o Client ID no Google Cloud (4 minutos)

### 2.1. Criar o projeto e ativar a Google Drive API
1. Acesse o [Google Cloud Console](https://console.cloud.google.com/) e crie um projeto novo (ex.: `Minha Glicemia`).
2. No menu lateral, vá em **APIs e Serviços → Biblioteca** (*Library*).
3. Pesquise por **Google Drive API**, clique no resultado e depois em **Ativar** (*Enable*).
   * *Sem este passo, o app retornará erro `403: SERVICE_DISABLED` ao tentar sincronizar.*

### 2.2. Configurar a Tela de Permissão OAuth (Conta `@gmail.com` pessoal)
1. Vá em **APIs e Serviços → Tela de permissão OAuth** (ou **Google Auth Platform → Público-alvo / Audience**).
2. Selecione **Externo** (*External*) e clique em **Criar**.
   * *Nota: a opção "Interno" só existe para contas corporativas Google Workspace; para contas `@gmail.com` comuns, o Google exige "Externo".*
3. Preencha os campos obrigatórios:
   * **Nome do app:** `Minha Glicemia`
   * **E-mail de suporte ao usuário:** selecione seu `@gmail.com`
   * **Dados de contato do desenvolvedor:** informe seu `@gmail.com`
   * Clique em **Salvar e continuar**.
4. Na etapa **Escopos** (*Scopes*), não precisa alterar nada — clique em **Salvar e continuar**.
5. Na etapa **Usuários de teste** (*Test users*) — **passo obrigatório**:
   * Clique em **+ Add Users**, digite o **seu próprio endereço `@gmail.com`** (e qualquer outra conta Google que você pretenda usar no celular ou PC) e clique em **Salvar**.
   * Mantenha o status do app em **Em teste** (*Testing*). **Não** clique em "Publicar app" (isso evita ter que passar pelo processo de auditoria/verificação do Google).

### 2.3. Criar o ID do Cliente OAuth (Web)
1. No menu lateral, vá em **APIs e Serviços → Credenciais → + Criar credenciais → ID do cliente OAuth**.
2. Em **Tipo de aplicativo**, escolha **Aplicativo da Web** (*Web application*).
3. Em **Origens JavaScript autorizadas** (*Authorized JavaScript origins*), clique em **+ Adicionar URI** e cole **apenas a URL base** do seu GitHub Pages:
   ```text
   https://seu-usuario.github.io
   ```
   * **Não** coloque `/MinhaGlicemia_PersonApp` e **não** coloque barra `/` no final.
4. Clique em **Criar** e copie o **ID do cliente** gerado (termina em `.apps.googleusercontent.com`).

---

## Passo 3: Conectar no App (PC e Celular)

1. Abra a URL do seu aplicativo no navegador (`https://seu-usuario.github.io/MinhaGlicemia_PersonApp/`).
2. Vá na aba **Drive & Ajustes**.
3. No card **Sincronização Google Drive**, cole o **Google OAuth Client ID (Web)**, mantenha marcada a opção de sincronização automática e toque em **Salvar e Sincronizar Drive**.
4. Na janela de login do Google, escolha o `@gmail.com` cadastrado nos *Usuários de teste*.
5. Quando aparecer a tela *"O Google não verificou este app"*:
   * Clique em **Avançado** (canto inferior esquerdo) → **Acessar seu-usuario.github.io (não seguro)**.
   * Marque a caixa de permissão para ver/gerenciar arquivos criados por este app no Google Drive e clique em **Continuar**.
6. Pronto! O topo do aplicativo mudará para **Drive sincronizado**. Repita esse mesmo login no celular usando o mesmo Client ID para que ambos compartilhem a mesma base.

---

## Onde o arquivo fica salvo no Google Drive?

* O arquivo **`minha-glicemia.json`** é criado automaticamente na **pasta raiz ("Meu Drive")** da conta Google conectada (fora de pastas).
* Para conferir: acesse [drive.google.com](https://drive.google.com) (ou abra o app do Drive no celular), vá em **Meu Drive** e procure por `minha-glicemia.json` (ou use a busca do Drive).
* **Dicas importantes:**
  * Você pode mover o arquivo `minha-glicemia.json` para qualquer pasta organizadora dentro do seu Google Drive — o app localiza o arquivo pelo nome/ID e continuará atualizando o mesmo arquivo.
  * Evite renomear o arquivo para outro nome, pois o app procura especificamente por `minha-glicemia.json`.
  * Caso faça edições tanto no PC quanto no celular, o app mescla automaticamente os registros sem duplicar entradas.

---

## Solução de Problemas (Erros Comuns)

| Erro exibido pelo Google | Causa | Como resolver |
| :--- | :--- | :--- |
| **`Erro 401: invalid_client` (`no registered origin`)** | A URL de onde o app foi aberto não bate com a origem cadastrada no Google Cloud (ou foi aberto dentro de um iframe como o Google Sites). | Abra o app diretamente pelo link `https://seu-usuario.github.io/...` e confira em **Credenciais → ID do cliente OAuth → Origens JavaScript autorizadas** se consta exatamente `https://seu-usuario.github.io` (sem barra no final e sem subpasta). Aguarde ~2 minutos após salvar. |
| **`Erro 403: access_denied` (app em fase de testes)** | A conta Google usada no login não está cadastrada como testadora do app. | Vá em **APIs e Serviços → Tela de permissão OAuth → Usuários de teste**, clique em **+ Add Users**, adicione o e-mail exato usado no login e salve. |
| **`Erro 403: SERVICE_DISABLED` (`Google Drive API has not been used...`)** | A biblioteca da API do Google Drive ainda está desativada no projeto do Google Cloud. | Acesse **APIs e Serviços → Biblioteca**, pesquise **Google Drive API**, clique em **Ativar** e aguarde 1 a 2 minutos antes de tentar sincronizar novamente. |
| **Sessão expirada após 1 hora** | Por padrão de segurança do Google Identity Services (client-side), o token de acesso dura cerca de 1 hora. | Seus registros continuam salvos instantaneamente no aparelho (`localStorage`). Basta tocar em **Sincronizar Google Drive** quando quiser enviar/puxar atualizações da nuvem. |

---

## Instalar como Aplicativo no Celular (Tela Cheia Real)

* **Android (Chrome):** abra o link do GitHub Pages no Chrome, toque nos **3 pontinhos (`⋮`)** no canto superior direito e selecione **Adicionar à tela inicial** (ou **Instalar aplicativo**).
* **iPhone / iPad (Safari):** toque no botão **Compartilhar** e selecione **Adicionar à Tela de Início**.
