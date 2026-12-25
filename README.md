# Firefight PT-BR

Tradução independente do Firefight para português do Brasil, por **FaryonSix**. O aplicativo traduz menus, mensagens de combate, botões, cenários e descrições de unidades da sua cópia do jogo.

## Baixar a versão 4.1

| Plataforma | Download | Versão do jogo compatível |
| --- | --- | --- |
| Windows 10 ou 11 | [Baixar tradutor para Windows (.zip)](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.1.0/Firefight_PTBR_Windows_4.1.0.zip) | Steam 13.4.1.0 |
| Android 8 ou superior | [Baixar tradutor para Android (.apk)](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.1.0/Firefight_PTBR_Android_4.1.0.apk) | 13.2.0 ARM64, APK completo |

Você precisa ter o jogo. O ZIP e o APK são os tradutores. Os outros arquivos em [Lançamentos](https://github.com/FaryonSix/FireFight-PT-BR/releases/latest) servem para a atualização automática e a conferência dos downloads.

**Já usa a versão 4.0?** Baixe o aplicativo 4.1 uma vez para ter as novas funções. No Android, atualize o tradutor por cima da versão 4.0, sem apagar seus dados, para conservar a chave da cópia pessoal.

## Windows

1. Feche o Firefight. Extraia a pasta do ZIP e abra **Firefight PT-BR.exe**. O aplicativo usa o .NET Framework 4.8.
2. Confira a pasta detectada pela Steam. Se necessário, clique em **Localizar jogo** e selecione o arquivo Firefight.exe.
3. Em **Opções → Componentes**, escolha menus, imagens, cenários e unidades. Todos vêm selecionados.
4. Clique em **Aplicar tradução** ou **Traduzir e jogar**. O aplicativo cria um backup antes de gravar.
5. Depois de jogar, use **Ver relatório** para consultar avisos. Para desfazer a tradução, abra **Backups** e escolha a data. As etapas posteriores à data selecionada também serão desfeitas.

Se você já usava outra versão do tradutor, ative **Atualizações → Reparar a tradução neste PC com o jogo fechado**. Restaurar um backup desativa essa opção. Ao trocar de versão do jogo na Steam, verifique novamente a compatibilidade.

O executável do Windows ainda não possui certificado público de assinatura de código. Confira a [lista de hashes SHA-256](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.1.0/SHA256SUMS.txt) antes de abrir o arquivo. Mantenha as proteções do sistema ativadas.

## Android

1. Faça backup das partidas. Use o APK original completo do Firefight 13.2.0 ARM64. Pacotes divididos e outras versões não são compatíveis.
2. Abra o tradutor e toque em **Selecionar APK original**. Reserve 4 GB livres. O aplicativo lê o arquivo escolhido e cria uma cópia traduzida no aparelho.
3. Em **Atualizações**, habilite **Verificar diariamente** e **Baixar sem perguntar**. Se quiser que o tradutor gere a nova cópia quando houver outro catálogo, marque **Refazer a cópia automaticamente** e autorize a leitura do original. Mantenha esse arquivo no lugar. Você pode revogar a autorização desmarcando a opção.
4. Ative os avisos de atualização para receber notificações. Salve a nova cópia e confirme a instalação no Android. Se a versão do jogo mudar, selecione o novo APK completo quando houver suporte. Também é possível gerar a cópia no Windows pela opção **Android**.

**Atenção à assinatura.** A cópia traduzida recebe uma chave local, diferente da assinatura oficial. O Android pode recusar a instalação sobre o jogo da loja. Em caso de conflito, preserve o jogo instalado e os dados dele. Use o mesmo aparelho e mantenha o tradutor instalado com seus dados para preservar a chave. As cópias geradas no Windows e no Android usam chaves diferentes. Não compartilhe o APK gerado, pois ele contém o seu jogo.

O tradutor Android foi testado em emulador com arquivos de laboratório. A versão 13.4.1 do jogo para Android ainda aguarda validação com o APK original completo. Os testes não incluíram partidas no APK comercial, compras ou serviços on-line.

## Como funcionam as atualizações

O projeto verifica as fontes disponíveis, reaproveita traduções anteriores e usa IA para preparar textos inéditos. A publicação automática de novos catálogos depende da validação da estrutura dos arquivos, do texto e da compatibilidade. Mudanças fora desses limites ficam em revisão. Uma atualização do jogo pode chegar antes do suporte do tradutor.

Os aplicativos conferem a assinatura digital do manifesto e o SHA-256 dos pacotes. A opção automática baixa novos textos e imagens. Se preferir aprovar cada atualização, desative o modo automático.

- **No PC**, o tradutor consulta o GitHub ao abrir e diariamente enquanto estiver aberto. Com o reparo autorizado, aplica os componentes escolhidos quando o jogo estiver fechado e os arquivos forem reconhecidos. Se estiver jogando, aguarda o encerramento da partida e do jogo.
- **No Android**, a consulta diária usa o agendamento do sistema e precisa de internet. Mesmo com regeneração automática, salvar e instalar a cópia continuam sob seu controle.
- **Sem internet**, o tradutor usa o pacote local. Se uma atualização falhar na verificação, a última versão válida permanece disponível.

Algumas edições adicionais podem receber apenas os textos e as imagens compatíveis. Nesse caso, menus e mensagens internos podem continuar no idioma original. Os aplicativos avisam quando sair uma nova versão do tradutor. Baixe-a em Lançamentos.

## Encontrou um trecho em inglês?

[Relate o problema](https://github.com/FaryonSix/FireFight-PT-BR/issues/new) com a plataforma, a versão do jogo, o cenário, a tela e uma captura. No Windows, **Relatar problema** prepara um ZIP local. Revise os arquivos antes de anexar e oculte informações pessoais. O tradutor não envia arquivos do jogo nem capturas automaticamente.

Os testes cobrem os textos e as imagens reconhecidos. Nomes próprios, siglas militares, vozes e conteúdo de mods podem permanecer no idioma original.

Projeto de fãs sem vínculo oficial com os desenvolvedores do Firefight.
