CONTROLE DE DESPESAS — APLICATIVO PWA
=====================================

O QUE É ISTO?
  Um aplicativo de controle de despesas pessoais que roda no navegador
  e pode ser instalado como app normal (PWA). Registra despesas e
  receitas, mostra o saldo do mês e permite exportar/importar backups.
  Não precisa de servidor, banco de dados nem conta: os dados ficam
  salvos apenas no aparelho onde o app é usado.

ARQUIVOS (publique a pasta inteira, com tudo o que está aqui dentro):
  index.html       -> o aplicativo completo (funciona sozinho)
  manifest.json    -> informações de instalação do app (nome, ícone, cores)
  sw.js            -> service worker: permite abrir sem internet
  icons/           -> ícones do app (Android, iPhone, desktop)
  README.txt       -> este arquivo

COMO PUBLICAR (guia completo em PDF acompanha este pacote):
  Caminho rápido (Netlify, ~10 min):
    1. Crie uma conta gratuita em netlify.com
    2. Acesse app.netlify.com/drop
    3. Arraste ESTA pasta (descompactada) para a página
    4. Pronto: você recebe um endereço https://...netlify.app

  Caminho profissional (GitHub Pages, ~15 min):
    1. Crie uma conta gratuita em github.com
    2. New repository -> nome "controle-despesas" -> Public -> Create
    3. "uploading an existing file" -> arraste os ARQUIVOS desta pasta -> Commit
    4. Settings -> Pages -> Source: "Deploy from a branch" ->
       Branch: main / (root) -> Save
    5. Em 1-2 minutos o app fica em
       https://SEU-USUARIO.github.io/controle-despesas/

COMO INSTALAR COMO APP:
  Android (Chrome): menu (3 pontinhos) -> "Instalar aplicativo"
  iPhone (Safari):  botao Compartilhar -> "Adicionar à Tela de Início"
  Computador (Chrome/Edge): icone de instalacao na barra de endereco

BACKUPS (importante):
  Os dados ficam só no navegador do aparelho. Para não perder nada ao
  trocar de celular ou limpar o navegador, use o botão "Exportar" dentro
  do app e guarde o arquivo .json no Google Drive (ou onde preferir).
  Para restaurar, use o botão "Importar".

AVISO:
  Use um único endereço como o "oficial" do seu app. Cada endereço
  guarda os próprios dados: se publicar em dois lugares diferentes,
  serão dois apps independentes.
