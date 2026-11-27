# Ganriel the Game - como instalar no celular (offline)

O jogo funciona 100% offline: nao usa nenhum servidor nem biblioteca externa.
Escolha UM dos caminhos abaixo.

## Caminho A - Instalar como app (o mais rapido, sem APK)
1. Hospede a pasta `www` num endereco https. Opcoes gratis e sem programar:
   - Netlify Drop: entre em app.netlify.com/drop e arraste a pasta `www`.
   - GitHub Pages: suba o conteudo de `www` num repositorio e ative Pages.
2. Abra o endereco no Chrome do Android.
3. Menu (tres pontinhos) > "Instalar app" (ou "Adicionar a tela inicial").
4. Pronto: o icone aparece com a sua imagem, abre em tela cheia e deitado, e depois da
   primeira abertura funciona sem internet.

## Caminho B - Gerar o APK de verdade sem instalar nada (GitHub Actions)
1. Crie um repositorio no GitHub e suba TODO o conteudo desta pasta (inclusive a pasta `.github`).
2. No repositorio abra a aba **Actions** > "Gerar APK" > **Run workflow**.
3. Espere uns 5 a 10 minutos. Ao terminar, abra a execucao e baixe **ganriel-apk** (um zip com o `app-debug.apk`).
4. Passe o APK para o celular e instale (permita "instalar apps desconhecidos" quando o Android pedir).
Observacao: e um APK de teste (debug). Para publicar na Play Store e preciso assinar um APK/AAB de release.

## Caminho C - Gerar o APK no seu computador (Android Studio)
1. Instale Node.js 20+ e o Android Studio.
2. Nesta pasta rode:
   npm install
   npx cap add android
   npx capacitor-assets generate --android --iconBackgroundColor "#0d0b16" --splashBackgroundColor "#0d0b16"
   npx cap sync android
   npx cap open android
3. No Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. (Opcional) Para travar deitado, no `AndroidManifest.xml` coloque `android:screenOrientation="sensorLandscape"` na tag `<activity>`.

## O que tem aqui
- `www/` - o jogo (index.html ja com a sua imagem na tela inicial), manifest, service worker e icones.
- `assets/` - icone e splash usados pelo APK.
- `capacitor.config.json`, `package.json`, `.github/workflows/build-apk.yml` - projeto que gera o APK.
