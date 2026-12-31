# Guia do Orkazen para Windows

O Orkazen põe agentes de IA numa conversa. Você pede, eles respondem ou fazem, e você confere. É uma versão de testes (beta). Confira o que os agentes dizem e fazem.

## Instalar

1. Baixe o instalador na [página oficial](https://github.com/yStaruck/orkazen) e abra. A instalação é só para o seu usuário e não pede administrador.
2. O instalador não tem assinatura digital, por isso o Windows pode mostrar um aviso. Continue apenas se o arquivo veio da página oficial.
3. Na primeira abertura, a tela inicial mostra o que falta: quem vai trabalhar, conta conectada e Git. Depois de instalar algo, volte ao app ou use **Verificar de novo**.

O **Git** guarda as versões dos arquivos. É o que permite revisar e desfazer. Para só conversar, não precisa. Ao remover o Orkazen, suas conversas ficam, a menos que você peça para apagar.

## Escolher quem trabalha

Você pode usar uma das opções abaixo, ou as duas.

**Conta paga (Claude ou Codex).** Instale o programa oficial (**Claude Code** ou **Codex**, há um botão para cada um) e use **Entrar no Claude** ou **Entrar no Codex**. O login acontece na janela do próprio programa. O Orkazen não vê a sua senha. O uso conta nos limites da sua conta. Em **Preferências → Contas** dá para ter contas extras. O app não troca de conta sozinho.

**IA grátis no PC.** Use **Usar grátis neste PC** ou **Preferências → IA no PC**. Não pede conta e não cobra. Depois de baixada, funciona sem internet. É mais lenta e erra mais.

| Modelo | Download | Memória do PC | Para que serve |
| --- | --- | --- | --- |
| Leve | 2,9 GB | 8 GB | Conversar, resumir avisos do Vigia e responder no grupo |
| Completo | 5,7 GB | 16 GB | Tudo isso, mais criar arquivos e organizar o PC |

O download pode ser cancelado e continuado depois.

**Se o antivírus retirar o motor.** O motor é o programa `llama-server.exe`, do projeto llama.cpp. Alguns antivírus o retiram por engano e o app avisa. Abra o antivírus, procure a quarentena, restaure o arquivo e marque a pasta dele como confiável, se você concordar. Se ele não estiver lá, use **Baixar o motor de novo**.

## Abrir um projeto

Um projeto é uma pasta do seu PC. Na tela inicial, escolha:

- **Abrir pasta**, para usar uma pasta que já existe.
- **GitHub**, para trazer um projeto da sua conta do GitHub.
- **Novo projeto**, para começar do zero.

Use só pastas em que você confia. Os agentes trabalham com a sua conta do Windows.

**Ctrl + K** procura conversas, projetos e comandos. **Ctrl + N** abre uma nova tarefa. **Ctrl + ,** abre as Preferências.

## Prontos para começar

Na tela inicial e na conversa vazia há sete pedidos prontos. Escolha um, responda às perguntas e use **Montar pedido**. A equipe é montada e o texto fica no campo da mensagem: revise e envie. Nada é enviado sozinho.

- **App de celular** usa o Flutter, que você precisa ter instalado. Para gerar o app de iPhone, é preciso um Mac.
- **Respostas para clientes** e **Semana de conteúdo** escrevem rascunhos em arquivos. Quem envia e publica é você.
- **Entender um programa** só serve para programas seus ou com autorização do dono. O arquivo não é executado.

## Conversar, Construir ou No PC

Os três botões ficam embaixo da mensagem.

**Conversar** só lê o projeto e responde. Nada muda.

**Construir** cria e muda arquivos no projeto. Por exemplo: "uma calculadora em HTML". A resposta pode trazer **Ver**, **Rodar**, **Abrir pasta** e **Desfazer**. Um agente constrói por vez em cada projeto. O Claude pede sua permissão antes de rodar comandos. **Rodar** um programa em Python exige o Python instalado. O modelo Completo serve para pedidos pequenos.

**No PC** usa só o modelo Completo, sem internet. Organiza, acha, move e renomeia arquivos em Área de Trabalho, Downloads, Documentos, Imagens, Músicas e Vídeos. Também abre pastas, documentos, programas e sites. Antes de mudar algo, mostra a lista e espera **Permitir** ou **Recusar**. Nada é apagado: o que sobra vai para **Para apagar**, e você decide.

Para mudanças grandes, prefira **Nova tarefa**, na tela **Tarefas**. Ela trabalha numa cópia separada, e você revisa antes de aceitar.

## Grupo de agentes

Use **Novo grupo** e escolha uma formação pronta ou monte a sua, com até seis participantes.

- **Em grupo:** responde quem entende do assunto. Quem não tem o que acrescentar fica quieto.
- **Lado a lado:** todos respondem a mesma pergunta, para comparar. Cada um gasta a própria cota.
- **@Nome** chama um agente. **@todos** chama todos. Antes de enviar, os rostos mostram quem vai responder.
- Um agente pode passar a palavra a outro, em até quatro falas por mensagem sua. Desmarque **Passam a palavra sozinhos** para decidir cada passagem.
- Quando um discorda do outro, aparece o motivo. Escolha **Pedir correção** ou **Manter como está**.
- **Cruzar respostas** faz cada agente conferir os outros. **Juntar com** pede uma resposta única.

## Revisar e desfazer

- **Ver arquivos**, na resposta, lista o que foi criado ou mudado. Em tarefas, use **Ver alterações**.
- **Desfazer** devolve os arquivos ao que eram antes daquela resposta. **Refazer** traz de volta.
- Desfazer não alcança arquivos que o Git ignora, nem o que um programa fizer fora da pasta.
- Se o app fechar no meio de um trabalho, use **Ver o que mudou** ao reabrir.
- No modo No PC, **Desfazer** devolve cada item ao lugar e ao nome de antes.
- O lápis ao lado de uma pergunta volta a conversa até ela. Isso não muda arquivos.

## Vigia

O Vigia observa sites, páginas, feeds, arquivos, logs, comandos, disco e memória. Ele fica no painel ao lado. Escreva, por exemplo, "Avise se meusite.com cair", confira e use **Salvar vigia**.

A observação não usa IA nem cota. Na primeira vez, pode ser preciso usar **Preparar o Vigia**, que baixa o Python (11 MB) só para o Orkazen.

Em **O que fazer**, escolha só avisar, resumir com o modelo do PC, chamar um integrante ou abrir um caso com a equipe. Resumo e agentes só funcionam com o app aberto. Para continuar avisando depois de fechar, marque **Continuar com o Orkazen fechado**.

## Plantão

É o caso que o Vigia abre quando a regra está em **Abrir um caso com a equipe**. As etapas aparecem no alto da conversa: percebeu, triou, propôs, conferiu, você decide, confirmado.

1. Se houver modelo no PC, ele filtra o aviso de graça.
2. Um agente propõe o conserto e outro confere.
3. Nada muda nos arquivos antes de você usar **Aprovar conserto**. Ou use **Dispensar**.
4. O Vigia confere se voltou ao normal. Em logs, páginas e feeds, confira você e use **Marcar como resolvido**.

Se o caso parar, leia o motivo e use **Continuar**. Se foi encerrado sem ação, há **Investigar mesmo assim**.

## Busca por sentido e lembrança

Baixe a **Busca por sentido** em **Preferências → IA no PC** (cerca de 121 MB). Ela roda no seu PC e serve também para quem usa só Claude ou Codex.

- Em **Ctrl + K**, pergunte com suas palavras, como "onde o login é conferido?". A primeira leitura do projeto pode demorar alguns minutos.
- Enquanto você escreve, o app pode mostrar **Vocês já falaram disso**. **Abrir** leva à conversa antiga. **Levar junto** copia a resposta para o seu pedido.

A busca pode errar. Confira o resultado.

## Voz

- **Ditar a mensagem** escreve o que você fala.
- **Ligar para os agentes** ouve, envia e lê a resposta. Fale por cima para interromper. Diga "pare" para calar ou "encerrar ligação" para sair.

Antes do primeiro uso, há um download de 70 ou 200 MB. O maior erra menos. O áudio fica no computador. Em Construir e No PC, nada é enviado sem o seu clique. Permissões de comandos nunca são dadas por voz.

## Celular

1. Em **Preferências → Celular**, ligue **Acesso pelo celular**.
2. Use **Parear um celular** e leia o código QR com a câmera.
3. Ligue **O novo aparelho pode enviar e parar** só se quiser comandar por ele.

Para usar fora de casa, instale o Tailscale no PC e no celular com a mesma conta, ative HTTPS no painel dele e rode `tailscale serve --bg 47821` no PC. O comando mostra o nome do PC: informe esse nome em Preferências → Celular. Também há a opção só no Wi-Fi de casa. Para tirar um aparelho, use **Revogar**. Não abra portas no roteador.

## Privacidade: o que sai do PC

- **Claude e Codex:** sua mensagem e o que o agente ler do projeto vão para a empresa dona do serviço. O mesmo vale para outros agentes de nuvem.
- **IA no PC, No PC, busca por sentido e transcrição de voz:** funcionam no seu computador.
- **Internet:** o app baixa o que você pede, consulta se há versão nova (dá para desligar em Preferências → Geral) e o Vigia acessa os sites que você mandar.
- **No seu disco:** o histórico fica protegido pelo Windows. Claude e Codex também guardam as conversas das tarefas. Desligue em **Preferências → Agentes → Continuar a conversa do agente**.
- A cópia separada do projeto protege suas mudanças, mas não isola o agente do resto do PC. Não cole senhas nas mensagens. Veja os [limites de segurança](../CONFIANCA.md).

## Problemas comuns

| O que acontece | O que fazer |
| --- | --- |
| Instalei o Claude, o Codex ou o Git e o app não vê | Use **Verificar de novo** |
| "Não está conectada" | Entre na conta de novo |
| A cota acabou | Espere renovar, troque de conta ou use a IA no PC |
| Nada é enviado em Construir | A pasta precisa de Git. Aceite ativar quando o app oferecer |
| O antivírus retirou o motor | Restaure da quarentena ou baixe o motor de novo |
| O app pede o Visual C++ | Use **Abrir a página da Microsoft** e instale |
| A prévia deu erro | Use **Pedir conserto**, revise o texto e envie |
| O modelo do PC errou | Faça um pedido menor ou use **Refazer com** outro agente |
| A janela não responde ao abrir | Segure **Shift** enquanto abre |
