# Roamies Android — canal de atualização

Este repositório é o canal de atualização dentro do app Roamies Android.
O app (a partir da v1.7) verifica uma vez por dia o arquivo `update.json`
neste repositório e, quando há versão nova, oferece baixar e instalar
pela aba Config — sem precisar baixar outro APK manualmente.

## Como publicar uma versão nova (passo a passo)

1. Crie este repositório no GitHub como **público**, com o nome
   `roamies-android`, na conta `guilhermefigueira51-alt`.
2. Suba estes dois arquivos na branch `main`: `update.json` e este
   `README.md`.
3. No GitHub, vá em **Releases → Draft a new release**:
   - Tag: `v1.7` (a mesma da `versionName` do `update.json`, com `v` na frente)
   - Title: `v1.7 — Atualização dentro do app`
   - Anexe o arquivo `Roamies-debug.apk` da versão (o asset tem que se
     chamar exatamente `Roamies-debug.apk`)
   - Publish release.
4. Pronto: o app passa a encontrar a v1.7 sozinho. O endereço do APK
   segue o padrão
   `https://github.com/guilhermefigueira51-alt/roamies-android/releases/download/<tag>/Roamies-debug.apk`.

## Para as próximas versões

1. Compile o APK novo (mesmo pacote `com.roamies.android` e mesma chave
   de assinatura `debug.keystore` — senão o Android não deixa atualizar
   por cima e os dados se perdem).
2. Publique uma Release nova com a tag da versão (ex.: `v1.8`) e o APK
   como asset.
3. Atualize o `update.json`: `versionCode` (tem que ser maior que o
   anterior), `versionName`, `changelog` (em português, o que mudou),
   `apkUrl` (com a tag nova) e `sizeBytes` (tamanho do APK em bytes).

## Formato do `update.json`

```json
{
  "versionCode": 8,
  "versionName": "1.7",
  "changelog": "O que mudou nesta versão, em português.",
  "apkUrl": "https://github.com/guilhermefigueira51-alt/roamies-android/releases/download/v1.7/Roamies-debug.apk",
  "sizeBytes": 1373525
}
```

Nada aqui contém chaves de API, senhas ou dados pessoais — só a versão,
o texto do que mudou e o endereço público do APK.
