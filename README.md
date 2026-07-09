# Espelho Doido — App Android

App de câmera com filtros de distorção engraçados, empacotado como app Android nativo via Capacitor.

## Pré-requisitos no seu computador
- Node.js instalado (https://nodejs.org)
- Android Studio instalado (https://developer.android.com/studio)

## Passo a passo

### 1. Instalar dependências
Dentro da pasta `espelho-doido-app`, rode no terminal:

```
npm install
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
```

### 2. Gerar o projeto Android
```
npx cap add android
```
Isso cria a pasta `android/` com um projeto Android completo (Gradle, ícones padrão, etc).

### 3. Aplicar as configurações de câmera
Substitua os arquivos que o Capacitor acabou de gerar pelos que já vêm prontos
na pasta `android-config/` deste projeto:

- Copie `android-config/app/src/main/AndroidManifest.xml`
  → para `android/app/src/main/AndroidManifest.xml` (substitua o existente)

- Copie `android-config/app/src/main/java/com/espelhodoido/app/MainActivity.java`
  → para `android/app/src/main/java/com/espelhodoido/app/MainActivity.java`
  (substitua o existente — é essa classe que libera a câmera dentro do WebView)

- Copie `android-config/app/src/main/res/xml/file_paths.xml`
  → para `android/app/src/main/res/xml/file_paths.xml` (crie a pasta xml se não existir)

### 4. Sincronizar
```
npx cap sync android
```

### 5. Abrir no Android Studio
```
npx cap open android
```
Conecte seu celular Android por USB (com "Depuração USB" ativada nas opções de
desenvolvedor) ou use um emulador com suporte a câmera, e clique em Run ▶.

Na primeira abertura o Android vai perguntar "Permitir que Espelho Doido acesse
a câmera?" — aceite, e o app já mostra o vídeo com os filtros aplicados.

### 6. Gerar o APK final (para instalar sem o Android Studio)
No Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
O arquivo `.apk` aparece em `android/app/build/outputs/apk/debug/`.
Copie esse arquivo para o celular e instale (pode ser necessário permitir
"instalar de fontes desconhecidas" nas configurações do Android).

## O que já está resolvido neste projeto
- Permissão `CAMERA` declarada no Manifest
- `MainActivity.java` customizada que:
  1. Pede a permissão de câmera do sistema ao abrir o app
  2. Libera automaticamente o `getUserMedia()` do JavaScript dentro do WebView
     (esse é o passo que a maioria dos tutoriais esquece, e é o motivo mais
     comum de "a câmera não liga" em apps Capacitor)
- Suporte a câmera frontal e traseira, com botão de troca dentro do app
- Todo processamento de imagem (os filtros) roda localmente, sem internet
