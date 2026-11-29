# ayo desktop

A ayo mora numa ilha no topo da tela do Windows. Dali ela acompanha o Claude Code, o GitHub, a música, as notas, o e-mail e os avisos.

Este repositório guarda só os instaladores. O código da ayo é privado.

## Instalar

1. Em [Releases](../../releases/latest), baixe o `ayo-desktop_<versão>_x64-setup.exe`.
2. Abra o arquivo. O instalador é por usuário e não pede senha de administrador.
3. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o instalador ainda não tem certificado de editor.

Depois de instalada, a ayo abre no topo da tela. O atalho **Ctrl+Alt+A** abre e fecha a ilha.

## Atualizações

A ayo procura versão nova sozinha, um minuto depois de abrir e depois a cada 6 horas. Quando acha, baixa em segundo plano e confere a assinatura. Um instalador com assinatura que não confere é apagado e não roda. Quando ela está pronta, a pílula avisa: clique, e a ayo fecha, instala e abre de novo. O mesmo botão fica em Central › Sobre.

Cada versão aqui leva o `latest.json` (versão, notas e assinatura) e o instalador.
