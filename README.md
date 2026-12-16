# Fokaite

Aplicativo de bem-estar, foco e rotina, com áreas de exercícios, sons, leitura, tarefas e conta.

## Código-fonte

O arquivo `fokaite-pwa-pronto.zip` contém o projeto web completo. Para desenvolver localmente:

1. Extraia o ZIP.
2. Entre na pasta `mindful-rhythm-retreat-main`.
3. Instale as dependências com `npm install` (ou Bun, conforme o lockfile).
4. Configure as variáveis de ambiente indicadas em `.env.example`.
5. Execute `npm run dev`.

O projeto usa TanStack Start com renderização no servidor. Portanto, o app web precisa ser publicado em um host compatível com o backend SSR; não basta publicar somente arquivos estáticos.

## PWA

A versão web inclui manifesto, ícones, service worker e página offline. Para instalar como PWA, publique a aplicação em HTTPS e abra o endereço no navegador compatível.

O cache offline é intencionalmente limitado a arquivos estáticos. Login, dados de conta, APIs e páginas personalizadas não são armazenados no cache.

## Android APK

O diretório `android-wrapper/` contém um aplicativo Android nativo mínimo que abre a versão publicada do Fokaite em uma WebView. Ele mantém o backend SSR hospedado e exige conexão com a internet para carregar o conteúdo principal.

O endereço configurado atualmente é:

`https://mindful-rhythm-retreat.lovable.app`

Se o domínio de produção mudar, atualize `APP_URL` e `APP_HOST` em `android-wrapper/app/src/main/java/com/fokaite/app/MainActivity.kt`, e o botão de reconexão em `android-wrapper/app/src/main/assets/offline.html`.

### Gerar APK de teste

No GitHub, abra **Actions → Build Fokaite Android APK → Run workflow**. Ao concluir, abra a execução e baixe o artefato `fokaite-android-debug-apk`.

O APK gerado por essa rotina é uma versão **debug**, destinada a testes e instalação manual. Antes de publicar na Play Store, será necessário configurar assinatura de release com uma chave protegida em GitHub Secrets e gerar também um Android App Bundle (AAB).

## Outras plataformas

- Android: APK (e AAB, após configurar release).
- iPhone/iPad: instalar a PWA pelo Safari; um app nativo iOS exige projeto e assinatura Apple próprios.
- Computadores: instalar a PWA em navegadores compatíveis; um instalador desktop nativo exige empacotamento separado.

Um APK não é compatível com iOS, Windows ou macOS.
