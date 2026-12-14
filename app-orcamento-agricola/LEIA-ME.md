# Planejamento/Orçamento CASA — app Android

Este projeto transforma a ferramenta HTML "Orçamento CASA" (Consolidado, Agrícola, Indústria, Oficina e Administrativo) num aplicativo Android (APK), usando o Capacitor. O código da tela é o mesmo do artefato: está em `www/index.html`. Desde a versão 1.1 o app se chama **Planejamento/Orçamento**; o pacote continua o mesmo, então instala por cima da versão Orçamento Agrícola.

## O que já está pronto

- Projeto Android completo (pasta `android/`), com nome **Planejamento/Orçamento** (antes Orçamento Agrícola), pacote `br.com.casa.orcamentoagricola` e ícone com o símbolo da Central Açucareira Santo Antônio.
- Cenários salvos **no próprio aparelho**.
- Exportação de CSV e JSON pelo **menu de compartilhar do Android** (WhatsApp, e-mail, Drive, salvar em arquivos).
- Automação que gera o APK sozinha no GitHub (`.github/workflows/build-apk.yml`, na raiz do repositório; roda só quando algo muda nesta pasta).

## Caminho A — gerar o APK no GitHub (não precisa instalar nada)

1. Crie uma conta em github.com (se ainda não tiver) e um repositório **privado**, por exemplo `orcamento-agricola-app`.
2. No repositório, clique em **Add file → Upload files** e arraste **todo o conteúdo desta pasta** (menos `node_modules`, se existir). Confirme em **Commit changes**.
3. Abra a aba **Actions**. A automação "Gerar APK" começa sozinha e leva uns 5 a 8 minutos.
4. Quando terminar (sinal verde), abra a execução e baixe o artefato **OrcamentoAgricola-apk** (vem em .zip; dentro está o `app-debug.apk`).
5. Passe o `app-debug.apk` para o celular e toque nele. O Android vai pedir para **permitir instalar apps desta fonte**: permita.

Para gerar uma nova versão: troque o arquivo `www/index.html` no repositório. A automação roda de novo.

## Caminho B — gerar o APK no computador

1. Instale o **Node.js 22** e o **Android Studio** (ele traz o Java e o SDK do Android).
2. Nesta pasta, abra um terminal e rode:
   ```
   npm install
   npx cap sync android
   npx cap open android
   ```
3. No Android Studio: **Build → Build App Bundle(s) / APK(s) → Build APK(s)**. O arquivo sai em `android/app/build/outputs/apk/debug/app-debug.apk`.

## Atualizar o app depois de mudar a ferramenta

1. Baixe a versão nova do HTML da ferramenta e salve como `www/index.html`.
2. Rode `npx cap sync android` (ou só envie o arquivo para o GitHub, no Caminho A).
3. Gere o APK de novo e instale por cima: os cenários salvos no aparelho continuam.

## Próximos passos (quando for o caso)

- **Play Store / distribuição oficial:** gerar APK/AAB **assinado** (chave da empresa). A conta de desenvolvedor Google tem taxa única.
- **iPhone:** o mesmo projeto gera o app iOS com `npx cap add ios`, mas a compilação exige um Mac (ou um serviço de build na nuvem) e a conta Apple Developer (anual).
- **Dados compartilhados entre pessoas:** hoje cada aparelho guarda os próprios cenários. Para a equipe trabalhar no mesmo orçamento, é preciso um banco de dados na nuvem.
