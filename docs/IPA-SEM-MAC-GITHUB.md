# IPA do AURORA sem ter Mac — compilando num Mac na nuvem (GitHub)

O ESign assina um `.ipa` **já compilado**. Compilar exige Xcode num Mac.
Este pacote resolve isso sem você ter Mac: o GitHub empresta um Mac na
nuvem (GitHub Actions, runner macOS com Xcode), compila o projeto e
entrega o `.ipa` **sem assinatura** — aí você assina no ESign e instala.

## O que já está pronto neste pacote

- `ios/Aurora.xcodeproj` — projeto iOS mínimo (Swift + WKWebView) com o
  jogo inteiro embutido em `ios/Aurora/index.html`, ícone, nome AURORA,
  tela deitada e fullscreen. Roda offline.
- `.github/workflows/build-ipa.yml` — a receita que o Mac na nuvem
  executa: compila em Release sem assinatura, empacota
  `Payload/Aurora.app` em `Aurora-sem-assinatura.ipa` e publica para
  download.
- `ios/Aurora.xcodeproj/xcshareddata/xcschemes/Aurora.xcscheme` —
  esquema compartilhado, para o Xcode da nuvem saber o que compilar.

## Passo a passo (uma vez só)

1. Crie uma conta grátis em https://github.com (se ainda não tiver).
2. Crie um repositório novo, por exemplo `aurora` (pode ser privado).
3. Suba o **conteúdo** desta pasta para o repositório
   (a pasta `.github` precisa ir junto, na raiz do repositório).
   - No computador: `git init`, `git add .`, `git commit`, `git push`.
   - Sem computador: peça ao Ronaldo para subir por você — ele só precisa
     que você conecte/autorize o GitHub.
4. No repositório, abra a aba **Actions**. A compilação começa sozinha
   no primeiro envio (ou clique em **Run workflow**).
5. Quando ficar verde (alguns minutos), abra a execução e baixe o
   artefato **Aurora-ipa-sem-assinatura** — dentro dele está o
   `Aurora-sem-assinatura.ipa`.
6. Assine esse `.ipa` no **ESign** com seu certificado e instale.
   O jogo abre deitado, em tela cheia, e funciona sem internet.

## Avisos honestos

- O `.ipa` sai **sem assinatura de propósito** — é assim que o ESign
  espera receber. Sem assinar, o iPhone não instala.
- A primeira compilação de verdade é essa na nuvem. Se o Xcode apontar
  algum erro, o log da aba Actions mostra onde foi — mande o erro para
  o Ronaldo que ele corrige e você roda de novo.
- Repositório público compila de graça sem limite prático; privado tem
  cota mensal gratuita de minutos (Mac conta 10x, mas cada compilação
  leva só alguns minutos).
- O progresso do jogo fica salvo dentro do app no iPhone. Se apagar o
  app, o save vai junto (use exportar código dentro do jogo se quiser
  guardar).
