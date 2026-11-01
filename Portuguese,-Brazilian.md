# FAQ — Português (Brasil)

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

Se algo não funcionar, leia este FAQ e o [guia](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (em inglês). Se não resolver, pergunte no [Discord](https://discord.gg/bSrpbd9) ou [abra uma issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose) com o arquivo de diagnóstico (**General → Collect diagnostics**).

### Como o aplicativo funciona? Posso ser banido?

O princípio é parecido com o do ACT: o aplicativo lê a memória do jogo em endereços conhecidos, o registro do chat para o chat e as caixas de diálogo para a história. Não altera o jogo nem seus arquivos e não guarda seus dados. É um intermediário entre o jogo e o mecanismo de tradução que você escolher (Google Translate, DeepL etc.). As regras da Square Enix proíbem ferramentas de terceiros em geral, mas não se conhece caso de detecção ou punição por algo assim: usar o aplicativo não difere muito de copiar uma linha, traduzir no navegador e colar a resposta. Mesmo assim não prometemos nada; você o usa por sua conta e risco.

### O que ele traduz?

Tudo o que chega ao registro do chat, os diálogos da história nos balões e as legendas das cenas.

### Onde baixo e o que é preciso?

Baixe o [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). É preciso Windows 10 ou 11 de 64 bits e o jogo em DirectX 11 (cliente de 64 bits). Não é preciso instalar o .NET. Funciona com o cliente global (EU/NA/JP), inclusive no teste grátis.

### Funciona no Linux, macOS ou consoles?

Linux: sim, quando o jogo roda no Wine; veja [TataruHelper no Linux](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md) (em inglês). macOS, cliente de 32 bits, DirectX 9 e PlayStation: não.

### Não consigo instalar / o antivírus reclama.

O SmartScreen avisa sobre qualquer programa que ainda não conhece: clique em **Mais informações** e depois em **Executar assim mesmo**. Alguns antivírus reagem ao fato de o aplicativo ler a memória de outro programa; adicione-o às exceções (ele fica em `%LocalAppData%\TataruHelper`). Se aparecer erro de KERNEL32.dll, instale todas as atualizações pendentes do Windows.

### «Couldn't find FFXIV process», mas o jogo está aberto.

Confira em ordem: o jogo foi iniciado antes do Tataru Helper (ou ao menos está rodando); o Tataru Helper roda como administrador (ele pede sozinho; não cancele); o jogo usa DirectX 11, não DirectX 9; nenhuma sobreposição como Overwolf ou RivaTuner está injetada no jogo; em um notebook com duas placas de vídeo, o jogo e o aplicativo usam a mesma. Se ainda assim nada: redefina as permissões de pastas com `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` num prompt de comando como administrador e reinicie o computador.

### O status está certo, mas nada é traduzido.

Veja [«When nothing is translated»](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated) no guia (em inglês): os tipos de mensagem do chat no jogo, o **FF Language**, as caixas dos canais, outro mecanismo.

### Um mecanismo parou de funcionar.

Os mecanismos gratuitos são usados pelas interfaces web deles e um serviço pode recusar pedidos por um tempo, principalmente depois de muitos seguidos. O aplicativo então passa sozinho para o próximo mecanismo ativado. Você pode esperar cerca de uma hora, reiniciar o aplicativo, usar uma VPN ou escolher outro mecanismo na página Translation. Os mecanismos com chave própria (DeepL API, OpenAI e outros) não têm esse problema. Se um mecanismo quebrar para todos, [avise-nos](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### Onde ficam as configurações e o log? Como faço backup?

As configurações e o `Log.txt` ficam em `%AppData%\TataruHelper`; para fazer backup das configurações, copie de lá o `UserSettingsNew.json`. O programa fica em `%LocalAppData%\TataruHelper`. No Linux ficam dentro do prefixo Wine do jogo: [veja aqui](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). **Collect diagnostics** empacota o log para você.

### Como o aplicativo se atualiza?

Sozinho: as versões novas são baixadas em segundo plano e instaladas quando o programa reinicia. **General → Tataru Updates** mostra a versão e pode verificar na hora. Não é preciso executar o `Setup.exe` de novo.

### Como mudo a fonte, as cores ou os atalhos?

Fonte, cores e comportamento ficam na página Appearance; atalhos em Hotkeys; cores dos canais do chat em Translation. Tudo está no [guia](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (em inglês). Uma combinação usada pelo sistema ou por outro programa não pode ser atribuída, e cada uma só pode ser usada uma vez.

### Tenho duas placas de vídeo, Overwolf, RivaTuner ou outra sobreposição.

Desative as sobreposições do jogo. Com duas placas de vídeo, force o jogo a usar uma no painel de controle AMD/Nvidia.

### O FPS cai quando o aplicativo está aberto.

No jogo, confira se «Limit frame rate when client is inactive» está desativado: System Configuration → Display Settings → Frame rate.

### A fala é traduzida duas vezes, atrasada ou nunca.

Logo após um patch do jogo, o modo de leitura do texto pode precisar de atualização; acompanhe os avisos no [Discord](https://discord.gg/bSrpbd9). Caso contrário, veja «nada é traduzido» acima e anexe o arquivo de diagnóstico ao relatar.

### Como traduzo meu próprio texto para falar com estrangeiros?

Adicione uma janela de chat separada, escolha o canal Echo no filtro dela e escreva no jogo `/e seu texto`.

### Posso colocar a tradução no OBS?

Como fonte separada ainda não; por enquanto capture a tela inteira ou a janela do jogo.

### Como posso ajudar?

Traduza a interface no [Crowdin](https://crowdin.com/project/tataru-helper), envie código por [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) ou fale do projeto para outras pessoas. Perguntas e ideias são bem-vindas no [Discord](https://discord.gg/bSrpbd9).
