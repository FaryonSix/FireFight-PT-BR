# Firefight PT-BR

Tradução independente do Firefight para português do Brasil, por **FaryonSix**. O aplicativo traduz menus, mensagens de combate, botões, cenários e descrições de unidades da sua cópia do jogo.

## Baixar a versão 4.2 com IA local

| Plataforma | Download | Versão do jogo compatível |
| --- | --- | --- |
| Windows 10 ou 11 x64 | [Baixar tradutor para Windows (.zip)](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.2.0/Firefight_PTBR_Windows_4.2.0.zip) | Steam 13.4.1.0 |
| Android 8 ou superior | [Baixar tradutor para Android (.apk)](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.2.0/Firefight_PTBR_Android_4.2.0.apk) | 13.2.0 ARM64, APK completo |

Você precisa ter o jogo. O ZIP e o APK são os tradutores. Os outros arquivos em [Lançamentos](https://github.com/FaryonSix/FireFight-PT-BR/releases/latest) servem para a atualização automática e a conferência dos downloads.

**Para atualizar o aplicativo**, baixe a versão 4.2.0 uma vez. O pacote revisado continua na versão 4.1.0 porque os textos e imagens da base não mudaram. No Android, atualize o tradutor sem apagar seus dados para conservar a chave da sua cópia.

## O que a IA faz

A tradução acontece no aparelho de cada jogador. O modelo vem junto com o aplicativo e funciona sem conta, chave de API, Codex ou conexão com a internet. O tradutor usa primeiro o catálogo revisado e tenta traduzir títulos, descrições e comentários inéditos em inglês. Ele reconhece variações de cor e textura em 30 imagens conhecidas e preserva a arte fora das áreas das letras. Os dois outros arquivos de imagem exigem correspondência exata.

A IA pode errar e não redesenha botões inéditos. Textos com marcadores ou siglas, artes incompatíveis e mudanças internas do jogo podem precisar de revisão. Abra **Testar IA local** para conferir o funcionamento no seu aparelho.

## Windows

1. Feche o Firefight. Extraia a pasta do ZIP e abra **Firefight PT-BR.exe**. O aplicativo usa o .NET Framework 4.8. O motor de IA já vem incluído.
2. Confira a pasta detectada pela Steam. Se necessário, clique em **Localizar jogo** e selecione o arquivo Firefight.exe.
3. Em **Opções → Componentes**, escolha menus, imagens, cenários e unidades. Todos vêm selecionados.
4. Clique em **Aplicar tradução** ou **Traduzir e jogar**. O aplicativo cria um backup antes de gravar.
5. Use **Opções → IA local** para conferir a configuração e **Ver relatório** para consultar trechos e avisos. Para desfazer a tradução, abra **Backups** e escolha a data. As etapas posteriores à data selecionada também serão desfeitas.

Se você já usava outra versão do tradutor, ative **Atualizações → Reparar a tradução neste PC com o jogo fechado**. Restaurar um backup desativa essa opção. O tradutor verifica o jogo ao abrir e enquanto permanece aberto. Se a Steam atualizar o Firefight com o tradutor fechado, abra-o novamente. Em edições mais recentes da série 13 com dados compatíveis, o modo local preserva o executável. O reparo espera o jogo fechar e pausa se houver pendências.

O executável do Windows ainda não possui certificado público de assinatura de código. Confira a [lista de hashes SHA-256](https://github.com/FaryonSix/FireFight-PT-BR/releases/download/v4.2.0/SHA256SUMS.txt) antes de abrir o arquivo. Mantenha as proteções do sistema ativadas.

## Android

1. Faça backup das partidas e reserve 4 GB livres. O tradutor procura o Firefight instalado. Se aparecer **Traduzir jogo instalado**, toque e confirme a leitura para criar uma cópia no próprio celular.
2. É necessário um APK completo e legível, com o jogo ARM64. Se a leitura direta não estiver disponível, use **Selecionar APK original** com um APK completo compatível com o catálogo. O tradutor não junta APKs divididos.
3. Para automatizar, habilite **Verificar diariamente** e **Baixar sem perguntar**. Marque **Refazer a cópia automaticamente** antes de autorizar a leitura do jogo. Com o arquivo escolhido manualmente, conserve o arquivo e selecione outro quando o jogo mudar.
4. Ative os avisos. Salve a cópia pendente e confirme a instalação no Android. Desmarcar a regeneração automática revoga a autorização de leitura futura.

O suporte de referência é para Firefight 13.2.0 ARM64. Em Android 11 ou superior, o aplicativo pode tentar traduzir somente os dados de edições posteriores instaladas pelo Google Play, se puder confirmar a origem e a estrutura do APK único. Esse modo é experimental.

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

## Componentes da IA

[OPUS-MT da Universidade de Helsinque](https://huggingface.co/Helsinki-NLP/opus-mt-en-ROMANCE) com [conversão ONNX de Xenova](https://huggingface.co/Xenova/opus-mt-en-ROMANCE), [ONNX Runtime](https://github.com/microsoft/onnxruntime) e, no Windows, [Eclipse Temurin 17](https://github.com/adoptium/temurin17-binaries/releases/tag/jdk-17.0.21.1%2B2) com [código-fonte do OpenJDK](https://github.com/adoptium/jdk17u). Avisos e licenças estão disponíveis nos aplicativos.

Projeto de fãs sem vínculo oficial com os desenvolvedores do Firefight.
