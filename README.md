# Dicionário de Acordes – Piano

Aplicativo Android offline com piano de duas oitavas, áudio pela Web Audio API, área para iniciantes e dicionário de acordes.

## Gerar o APK pelo GitHub
1. Crie um repositório no GitHub.
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório.
3. Abra a aba **Actions** e selecione **Gerar APK Android** (ou aguarde o build automático após enviar para `main`).
4. Abra a execução concluída e baixe o artefato `dicionario-de-acordes-apk`.
5. Dentro dele estará `app-debug.apk`. Esse é o APK para instalar no Android.

O APK de depuração é adequado para testes e instalação manual. Para publicar na Play Store, será necessário gerar uma versão de release assinada.

## Estrutura
- `app/src/main/assets/index.html`: aplicativo HTML, CSS e JavaScript.
- `app/src/main/java/.../MainActivity.java`: tela Android que abre o app localmente.
- `app/src/main/res/mipmap-*`: ícone do aplicativo.
- `.github/workflows/build-apk.yml`: automação de build.

Não usa bibliotecas JavaScript externas nem precisa de internet durante o uso.
