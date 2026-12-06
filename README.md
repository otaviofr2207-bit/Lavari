Lavari
<p align="center">
  <img src="lavari_logo.png" alt="Lavari" width="120">
</p><h3 align="center">Um navegador com identidade própria.</h3><p align="center">
  Um navegador independente inspirado no visual do Safari, desenvolvido para Windows.
</p><p align="center">
  <a href="https://github.com/otaviofr2207-bit/Lavari/releases/tag/v1.5.7">Baixar Lavari</a>
  ·
  <a href="https://github.com/otaviofr2207-bit/Lavari/releases">Versões</a>
</p>Sobre o Lavari
O Lavari é um navegador independente desenvolvido por Otávio. Seu projeto combina uma interface inspirada no Safari com recursos próprios de navegação, personalização, privacidade e produtividade.

O navegador utiliza tecnologias Qt para exibir páginas da web e foi desenvolvido com foco em uma experiência integrada ao Windows, incluindo compatibilidade visual com o WacOS quando ele está instalado.
O Lavari é um projeto independente. Não é um produto oficial da Apple ou do WacOS e não possui afiliação, patrocínio ou endosso dessas marcas ou projetos.

Funcionalidades
- Interface inspirada no Safari: barra de navegação central, abas e elementos visuais próprios.
- Mini-Player flutuante do YouTube: permite manter o vídeo em uma janela separada enquanto você utiliza outras abas ou aplicativos. Também possui controles próprios e integração com o botão legítimo de pular anúncio quando o YouTube o disponibiliza.
- Perfis isolados: mantenha cookies e dados de navegação separados por perfil.
- Navegação privada: abra uma janela privada com dados temporários separados.
- Favoritos e lista de leitura: salve páginas para acessar depois.
- Histórico com pesquisa: consulte e gerencie páginas visitadas.
- Grupos de abas: organize abas salvas em grupos.
- Downloads: acompanhe downloads, escolha como salvar arquivos e abra a pasta de destino.
- Relatório de privacidade (ITP): acompanha solicitações de rastreadores bloqueadas pelo navegador.
- Personalização de páginas: use o Modo Leitor, Destaques e Resumo da Página, controles para ocultar distrações e CSS personalizado.
- Modo Escuro Adaptativo: aplique uma aparência escura às páginas compatíveis.
- Estúdio Responsivo: teste páginas em dimensões de dispositivos como iPhone, Pixel e iPad, além de tamanhos personalizados.
- Zoom por site: ajuste o zoom de cada domínio.
- Tradução de páginas: opção para traduzir a página para português.
- Tela cheia: suporte a tela cheia do navegador e de conteúdos compatíveis.
- Ferramentas de desenvolvimento: acesso ao Web Inspector / DevTools.
A disponibilidade e o comportamento de alguns recursos podem variar conforme o site visitado.
Integração com WacOS
Quando o WacOS está presente, o Lavari pode acompanhar configurações visuais do ambiente, como tema, aparência e cor de destaque. A integração também permite adaptar elementos da interface ao estilo configurado no WacOS.

O Lavari continua funcionando como um projeto independente e não exige que o WacOS esteja instalado para ser utilizado.
Download e instalação
Acesse a página oficial de Releases:

Baixar o Lavari pelo GitHub
1. Baixe o arquivo Lavari_Setup.zip da versão desejada.
2. Extraia o ZIP.
3. Execute LavariInstaller.exe.
4. Autorize a solicitação do Windows, caso apareça.
5. Aguarde a instalação.
O instalador é autossuficiente: o navegador está incluído no próprio executável. Não é necessário manter uma pasta adicional do Lavari ao lado do instalador.

O instalador configura o Lavari em C:\Program Files\Lavari, cria atalhos na Área de Trabalho e no Menu Iniciar e registra a opção de desinstalação do Windows.
Atualizar
Quando uma nova versão estiver publicada, abra Ajustes → Atualizações no Lavari e procure por atualizações. O navegador consulta as Releases do repositório oficial e utiliza o pacote Lavari_Setup.zip.

Também é possível baixar manualmente a versão mais recente pela página de Releases e executar o instalador. Ao atualizar, os dados pessoais do navegador são preservados.
Dados e privacidade
Os dados do usuário são armazenados localmente em:
%APPDATA%\Lavari
Essa pasta pode conter:
Arquivo ou pasta	Conteúdo
lavari.db	Histórico, favoritos, ajustes, grupos de abas, zoom e preferências
profiles/	Cookies, logins e dados dos perfis
temp_downloads/	Arquivos temporários abertos pelo botão Abrir
crash.log	Registro de erros para diagnóstico


As atualizações preservam essa pasta. A desinstalação também mantém os dados pessoais; para removê-los, o usuário deve apagar a pasta %APPDATA%\Lavari separadamente.

O relatório ITP apresenta informações sobre solicitações de rastreadores identificadas pelo navegador. Isso não significa que todo tipo de rastreamento ou coleta de dados na internet seja bloqueado.
Requisitos
Para instalar
- Windows compatível com o instalador.
- Permissão para instalar aplicativos em C:\Program Files.
Para executar pelo código-fonte
- Python 3.10 ou superior.
- PySide6 e QtWebEngine.
Executar pelo código-fonte
Clone o repositório:
git clone https://github.com/otaviofr2207-bit/Lavari.git
cd Lavari
Instale a dependência principal:
python -m pip install PySide6
Execute:
python app.py
O projeto também contém suporte alternativo a PyQt6 com PyQt6-WebEngine, conforme as dependências disponíveis no ambiente.
Compilar o instalador
No Windows, com Python instalado:
1. Extraia o código-fonte.
2. Execute build_exe.bat.
3. Aguarde a instalação das dependências e a geração dos arquivos.
Ao concluir, a pasta dist conterá:
Arquivo	Descrição
LavariInstaller.exe	Instalador autossuficiente
Lavari_Setup.zip	Pacote ZIP de publicação, contendo somente o instalador


Para publicar uma versão, anexe dist\Lavari_Setup.zip a uma Release do GitHub com a versão correspondente.
Tecnologias
- Python — lógica e estrutura do aplicativo.
- PySide6 / Qt — interface gráfica.
- QtWebEngine — mecanismo de exibição das páginas web.
- SQLite — armazenamento local de histórico, favoritos, preferências e outros dados.
- PyInstaller — geração dos executáveis e do instalador.
Atalhos
Atalho	Ação
Ctrl + T	Nova aba
Ctrl + N	Nova janela
Ctrl + Shift + N	Nova janela privada
Ctrl + D	Adicionar ou remover favorito
Ctrl + Y	Histórico
Ctrl + Shift + B	Mostrar ou ocultar a barra de favoritos
Ctrl + Shift + P	Mini-Player flutuante do YouTube
Ctrl + Shift + R	Modo Leitor
Ctrl + Alt + R	Estúdio Responsivo
Ctrl + ,	Ajustes
Ctrl + =	Aumentar zoom
Ctrl + -	Reduzir zoom
Ctrl + 0	Restaurar zoom
F11	Tela cheia
F12	Web Inspector / DevTools


Direitos autorais e licença
Copyright © 2026 Otávio. Todos os direitos reservados.

O código original, a identidade visual, a marca e os recursos criados especificamente para o Lavari pertencem ao autor, exceto por componentes de terceiros, que seguem suas próprias licenças.

Modificações para uso pessoal são permitidas. Versões modificadas não podem se apresentar falsamente como o projeto original. A autoria e os avisos de direitos autorais devem ser preservados. A venda ou distribuição comercial de versões modificadas exige autorização prévia do autor.

O Lavari utiliza tecnologias de terceiros, incluindo Python, PySide6 e QtWebEngine, sujeitas às respectivas licenças.

Consulte [COPYRIGHT.md](COPYRIGHT.md) para os termos completos.
Autor
Otávio
Projeto: Lavari Browser
TikTok: @otavio_45ofc
<p align="center">
  <strong>Lavari — A browser with its own identity.</strong>
</p>
