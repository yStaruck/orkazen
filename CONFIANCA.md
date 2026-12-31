# O que fica no seu PC e o que sai dele

Vale para o Orkazen 0.10.0. Escrito para quem vai decidir se a equipe pode usar.

## Em uma tabela

| Dado | Onde fica | Sai do PC? |
| --- | --- | --- |
| Conversas, tarefas e metas | no perfil do app, cifradas para a sua conta do Windows | não |
| Código e arquivos do projeto | na pasta que você abriu | só o que o agente em uso lê, para o provedor dele |
| Pedidos e respostas do Claude, Codex e outros agentes externos | na CLI oficial de cada um | sim, para o provedor, pela conta que você conectou |
| Pedidos e respostas do modelo local | na memória do PC | não |
| Senhas e login | na ferramenta oficial de cada agente | o Orkazen não lê nem mostra |
| Áudio do microfone | só na memória, durante a fala | não; o texto segue como uma mensagem digitada |
| Regras e avisos do Vigia | no perfil do app, em texto simples | só as visitas aos endereços que você mandou vigiar |
| Índice da busca por sentido | no perfil do app: só números e identificadores dos arquivos do projeto, sem o texto; conversas não são gravadas nele | não |
| Texto de um aviso, quando a regra chama um agente ou o Plantão | na conversa do caso | sim, para o provedor do agente escolhido; com "Só avisar" ou "Resumir com o modelo do PC", não |
| Registro exportado | em Documentos, sem cifra | só se você compartilhar |

Não há telemetria, anúncio nem conta do Orkazen. A IA grátis, a voz e o Python do Vigia são baixados uma vez, só com o seu clique, do GitHub, do Hugging Face, do registro do Ollama e do python.org. Ao abrir, o app consulta no GitHub se há versão nova; dá para desligar em Preferências.

## Quem decide

- Em **Conversar**, os agentes só leem.
- Em **Construir**, eles escrevem na pasta do projeto, e **Desfazer** volta. Comandos pedem aprovação.
- Em **Tarefas**, eles trabalham numa cópia Git, e você decide o que entra.
- O **Vigia** observa. Ele não envia mensagens, não publica e não muda arquivos.

## Limites que você precisa conhecer

- Os agentes rodam com a sua conta do Windows. A cópia Git separa mudanças, mas **não é uma sandbox**. Use em projetos de confiança.
- O instalador ainda não tem assinatura digital, e o Windows pode avisar. Confira o SHA-256 publicado com ele.
- O filtro de segredos reconhece formatos comuns e pode deixar passar outros. Revise um registro antes de compartilhar.
- Não há painel central, login único nem instalação gerenciada para empresas.

## Para uma equipe pequena testar

1. Escolha um projeto sem dados de cliente.
2. Use contas de trabalho nos agentes e confira, no contrato de cada provedor, se eles usam os seus dados para treino.
3. Combine quem aceita as mudanças. O **registro do projeto** mostra quem pediu, quem fez, o que foi autorizado e como cada discordância terminou.
4. Conte o que quebrou em [Issues](https://github.com/yStaruck/orkazen/issues), sem dados sensíveis.
