# Ditto

> Fale suas tarefas do dia. O Ditto organiza o seu backlog.

**Ditto** é um planner/backlog web e open source com entrada por voz. Você fala o que precisa fazer, a IA transforma a fala em itens de backlog estruturados, e você revisa, edita e marca como concluído.

## Como funciona

1. **Fale** — toque no microfone e descreva suas tarefas do dia, do jeito que vier à cabeça.
2. **Transcrição** — o próprio navegador transcreve o áudio (Web Speech API), sem enviar sua voz para servidores de terceiros.
3. **Estruturação com IA** — o texto é enviado a um modelo de linguagem (via OpenRouter), que separa as tarefas e sugere título, descrição, prioridade e prazo.
4. **Revise e execute** — edite os itens, reorganize o backlog e marque o que foi concluído.

## Stack planejada

| Camada | Tecnologia |
| --- | --- |
| Front-end | App web (hospedado na Vercel) |
| Voz → texto | Web Speech API do navegador |
| IA | OpenRouter (modelos de linguagem) |
| Back-end | Função serverless na Vercel, que protege a chave da OpenRouter |
| Banco de dados | Supabase (Postgres) |

Tudo pensado para rodar nos planos gratuitos.

## Status

🚧 Em fase inicial: definição de identidade visual, design e arquitetura. Ainda não há código da aplicação.

## Roadmap

- [ ] Paleta de cores e identidade visual
- [ ] Design das telas
- [ ] Diagrama de arquitetura
- [ ] Captura e transcrição de voz
- [ ] Estruturação das tarefas com IA
- [ ] Backlog editável com persistência no Supabase
- [ ] Deploy na Vercel

## Contribuindo

Contribuições são bem-vindas! Abra uma issue para sugerir ideias ou relatar problemas.
