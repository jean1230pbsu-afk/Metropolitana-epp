METROPOLITANA - REGISTRO OPERACIONAL (projeto Android)

Este projeto contém o aplicativo web empacotado dentro de um app Android WebView.
A logo oficial está incorporada no HTML.

COMO GERAR O APK:
1. Instale o Android Studio em um computador.
2. Abra o Android Studio e escolha "Open".
3. Selecione a pasta MetropolitanaAndroid.
4. Aguarde a sincronização do Gradle e a instalação do Android SDK 35, se solicitada.
5. Para gerar APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
6. O APK de teste será gerado em:
   app/build/outputs/apk/debug/app-debug.apk

Observação:
- O registro usa o armazenamento local do aplicativo/navegador. Os dados não são
  sincronizados entre celulares nesta versão.
- Para publicar ou distribuir amplamente, gere uma versão assinada em
  Build > Generate Signed Bundle / APK.
