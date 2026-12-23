# CORE V2.2 — Android

Repositório de preparação do aplicativo Android offline da CORE.

O workflow `.github/workflows/android-apk.yml` compila um APK de depuração usando GitHub Actions.

## Estrutura esperada

O código-fonte completo precisa estar em `CORE_V2_2/`, incluindo `CORE_V2_2/android/` com o projeto Gradle e o módulo `app`.

## Compilação

Depois de enviar os arquivos-fonte:
1. Abra a aba Actions.
2. Execute **Build CORE Android APK** ou faça push dos arquivos.
3. Baixe o artefato **CORE-V2.2-debug-APK** quando a execução terminar com sucesso.

A compilação ainda depende do envio do código-fonte e dos assets do projeto.
