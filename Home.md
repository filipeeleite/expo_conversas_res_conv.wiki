Aqui estão detalhadas maiores informações sobre a aplicação de apoio da exposição:
## Conversas, resistência e convergência
Concepção e desenvolvimento: Filipe Leite

Versão no momento da escrita desta documentação: v3.2.1;
### Markup
Toda a aplicação está em uma div `getElementById("app")` que contém (Nesta ordem):
- `getElementsByClassName("loading-animation")[0]` `<div>` -  Animação de carregando
- `getElementsByClassName("mainLogo")[0]` `<a>` - Logo Inicial (Link para re-load em index)
- `getElementsByClassName("mainMenu")[0]` `<div>` - do Menu Principal
- `getElementsByTagName("footer")[0]` `<footer>` - Logomarcas
- `getElementById("appContent")` `<div>` - do conteúdo para a página que pode estar sendo exibida
- &nbsp;&nbsp;&nbsp;&nbsp; `getElementsByClassName("block texto-mostra")[0]` `<div>` - Texto da Mostra
- &nbsp;&nbsp;&nbsp;&nbsp; `getElementsByClassName("block artistas")[0]` `<div>` - Artistas
- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `getElementById("selecaoDiv")` `<div>` - Menu para Selecionar o artista
- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `getElementsByClassName("sections")[0]` `<div>` - Container de todos os artistas
- &nbsp;&nbsp;&nbsp;&nbsp; `getElementsByClassName("block curador")[0]` `<div>` - Curador
- &nbsp;&nbsp;&nbsp;&nbsp; `getElementsByClassName("block instituicao")[0]` `<div>` - Serviço
- &nbsp;&nbsp;&nbsp;&nbsp; `getElementsByClassName("back-to-menu")[0]` `<div>` - Botão para voltar ao menu inicial (apenas visível no modo mobile)

### JavaScript
A aplicação carrega diversas variáveis na memória:
- `artistas` `{ 51 : Nome do Artista - XX }`
- `texto` `{ pt[0], en[0]; 0 -> elemento do texto }`
- `narrativa` `{ artista_xx : { pt[0], en[0] }...}`
- `animacaoLogo()` - Animação da logomarca
- `blockTextoMostra()` - Constrói o texto da mostra
- `constructorSelecaoDivArtistas()` - Constrói o menu de seleção dos artistas
- `constructorDivArtista()`- Constrói as sessões dos artistas
- `pageLoaded` - *Boolean* para carregar devidamente o estado inicial da aplicação
- `logoPlayState`- *Boolean* para saber que a animação da logomarca foi executada
- `menuArtistsIsOpen` - *Boolean* para função `menuArtists()` que abre e fecha o este menu
- `clientDesktop`- *Boolean* que define se aplicação funcionará para ambiente Desktop
- `localStorage.changeToEnglish` - *Boolean* que define se a próxima interação com `changeLang()` exibirá elementos em português ou não (setar língua da aplicação)
- `selecaoDivInnerHTML` - *string* que preenche o menu de seleção do artista
- `iD_artistaSelecionado` - *string* que representa o número do artista que deve ser exibido no momento (clicando no menu, recebendo QR code ou lendo url)
- `modeChangedAlerted` - *Boolean* se usuário foi alertado sobre mudança de modo desktop ou mobile - (para `setInterval()` não executar novos alertas depois que o primeiro executar)
####
- Se a aplicação ler `#en`na url, vai ser setada para Inglês
- Se a aplicação ler `#artista_xx`, vai chamar abertura da respectiva página do artista
- Se `clientDesktop == true` vai rodar animação da logo
- Se `clientDesktop == true && url index` vai abrir página de texto da mostra

####
- Aplicação fica sempre testando se a janela foi modificada para outro formato de tela (mobile para desktop ou desktop para mobile), caso seja, irá alertar o usuário para que atualize o browser e carregue as variáveis corretas e a aplicação controle o DOM corretamente.
