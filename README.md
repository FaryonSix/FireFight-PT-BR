# Firefight PT-BR

Tradução independente do Firefight para português do Brasil, por **FaryonSix**. O aplicativo traduz menus, mensagens de combate, botões, cenários e descrições de unidades da sua cópia do jogo.

## Baixar a versão 4.0

| Plataforma | Download | Versão do jogo compatível |
| --- | --- | --- |
| Windows 10 ou 11 | [Baixar tradutor para Windows (.zip)](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.0.0/Firefight_PTBR_Windows_4.0.0.zip) | Steam 13.4.1.0 |
| Android 8 ou superior | [Baixar tradutor para Android (.apk)](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.0.0/Firefight_PTBR_Android_4.0.0.apk) | 13.2.0 ARM64, APK completo |

Você precisa ter o jogo. O ZIP e o APK são os tradutores. Os outros arquivos em [Lançamentos](https://github.com/FaryonSix/FireFight-PT-BR/releases/latest) servem para a atualização automática e a conferência dos downloads.

## Windows

1. Feche o Firefight. Extraia a pasta do ZIP e abra **Firefight PT-BR.exe**. O aplicativo usa o .NET Framework 4.8.
2. Confira a pasta detectada pela Steam. Se necessário, clique em **Localizar jogo** e selecione o arquivo Firefight.exe.
3. Em **Opções → Componentes**, escolha menus, imagens, cenários e unidades. Todos vêm selecionados.
4. Clique em **Aplicar tradução** ou **Traduzir e jogar**. O aplicativo cria um backup antes de gravar.
5. Depois de jogar, use **Ver relatório** para consultar avisos. Para desfazer a tradução, abra **Backups** e escolha a data. As etapas posteriores à data selecionada também serão desfeitas.

Se você já usava outra versão do tradutor, ative **Atualizações → Reparar a tradução neste PC com o jogo fechado**. Restaurar um backup desativa essa opção. Ao trocar de versão do jogo na Steam, verifique novamente a compatibilidade.

O executável do Windows ainda não possui certificado público de assinatura de código. Confira a [lista de hashes SHA-256](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.0.0/SHA256SUMS.txt) antes de abrir o arquivo. Mantenha as proteções do sistema ativadas.

## Android

1. Faça backup das partidas. Use o APK original completo do Firefight 13.2.0 ARM64. Pacotes divididos e outras versões não são compatíveis.
2. Abra o tradutor e toque em **Selecionar APK original**. Reserve 4 GB livres. O aplicativo lê o arquivo escolhido e cria uma cópia traduzida no aparelho.
3. Salve a cópia em uma pasta de sua escolha. Se desejar instalá-la, confirme a instalação no Android. Também é possível gerar a cópia no Windows pela opção **Android**.

**Atenção à assinatura.** A cópia traduzida recebe uma chave local, diferente da assinatura oficial. O Android pode recusar a instalação sobre o jogo da loja. Em caso de conflito, preserve o jogo instalado e os dados dele. Use o mesmo aparelho e mantenha o tradutor instalado com seus dados para preservar a chave. As cópias geradas no Windows e no Android usam chaves diferentes. Não compartilhe o APK gerado, pois ele contém o seu jogo.

A versão para Android foi testada em emulador e com arquivos de laboratório. Falta confirmar uma partida completa no APK comercial compatível. Compras e serviços on-line não foram validados.

## Como funcionam as atualizações

Ao abrir, o tradutor consulta o GitHub e confere a assinatura digital do manifesto e o SHA-256 dos pacotes. A opção automática baixa os novos textos e imagens para as versões compatíveis. Se preferir aprovar cada atualização, desative o modo automático.

- **No PC**, o tradutor pode aplicar os componentes escolhidos quando a instalação estiver autorizada, o jogo estiver fechado e os arquivos forem reconhecidos.
- **No Android**, após receber novos textos ou imagens, gere outra cópia e confirme a instalação.
- **Sem internet**, o tradutor usa o pacote local. Se uma atualização falhar na verificação, a última versão válida permanece disponível.

O canal atualiza os pacotes de tradução. Uma nova versão do tradutor precisa ser baixada em Lançamentos. Uma atualização do Firefight pela Steam ou pelo Google Play pode exigir um novo tradutor.

## Encontrou um trecho em inglês?

[Relate o problema](https://github.com/FaryonSix/FireFight-PT-BR/issues/new) com a plataforma, a versão do jogo, o cenário, a tela e uma captura. No Windows, **Relatar problema** prepara um ZIP local. Revise os arquivos antes de anexar e oculte informações pessoais. O tradutor não envia arquivos do jogo nem capturas automaticamente.

Os testes cobrem os textos e as imagens reconhecidos. Nomes próprios, siglas militares, vozes e conteúdo de mods podem permanecer no idioma original.

Projeto de fãs sem vínculo oficial com os desenvolvedores do Firefight.
