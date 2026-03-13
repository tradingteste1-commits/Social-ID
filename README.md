# ID Converte Android

Projeto Android nativo em Kotlin que abre o site `https://idconverte.lovable.app/` dentro de uma `WebView`.

## O que já está feito

- App Android nativa com `WebView`
- JavaScript e DOM Storage ativados para suportar apps web modernas
- Pull to refresh
- Barra de progresso de carregamento
- Botão voltar do Android a navegar no histórico da web
- Suporte a upload de ficheiros via `<input type="file">`
- Ícone e nome da app
- Workflow de GitHub Actions para gerar uma APK debug instalável

## Opção 1: Gerar a APK no GitHub (sem Android Studio)

1. Cria um repositório novo no GitHub.
2. Envia todo este projeto para o repositório.
3. Vai ao separador **Actions**.
4. Executa o workflow **Build Android APK**.
5. No fim, descarrega o artefacto `idconverte-debug-apk`.
6. Instala o `app-debug.apk` no teu Android.

## Opção 2: Gerar a APK no Android Studio

1. Abre este projeto no Android Studio.
2. Espera o sync das dependências.
3. Vai a **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Instala a APK gerada no teu telemóvel.

## Personalizações rápidas

### URL do site

Edita:

- `app/src/main/res/values/strings.xml`

Campo:

- `start_url`

### Nome da app

Edita:

- `app/src/main/res/values/strings.xml`

Campo:

- `app_name`

### Package name

Atualiza estes locais se quiseres outro identificador:

- `app/build.gradle`
- `app/src/main/java/app/idconverte/android/MainActivity.kt`
- `app/src/main/AndroidManifest.xml`

## APK release para publicação

Este projeto já está pronto para gerar APK debug instalável. Para publicar na Play Store ou distribuir uma versão release assinada, o próximo passo é criar uma keystore e configurar assinatura release.
