# Estudo de caso — Testes de validação no portal Central de Demandas

**Maylton Braga** · em transição de produção de vídeo para QA (testes de software)

## Contexto

O portal **Central de Demandas** (`portal-interno.exemplo.com/portal`, v7.8) é o formulário onde clientes internos pedem produção audiovisual à produtora. Testei o formulário completo, sem enviar nenhuma demanda real — todos os testes pararam na tela de revisão, antes do envio.

## O que eu testei

Os 7 tipos de produção — Live, Captação de vídeo, Captação e edição de fotos, Edição de vídeos, Cobertura de evento, Motion e Podcast — em 3 etapas: identificação, briefing e revisão.

Para cada tipo:
- envio com todos os campos vazios;
- dado inválido (e-mail, telefone, data no passado, quantidade 0);
- preenchimento válido até a revisão, conferindo se a revisão refletia exatamente o que foi digitado.

## Principais achados

| ID | Achado | Severidade | Prioridade |
|---|---|---|---|
| QA-01 | Quantidade de participantes muda na revisão (Cobertura): digitei 200 e a revisão mostrou 197; 100 virou 97 e 50 virou 47 | Alta | P0 |
| QA-02 | “Limpar rascunho” não faz nada (confirmado 3 vezes) | Média | P1 |
| QA-03 | Horário de término antes do início é aceito (Cobertura): evento das 09:00 às 08:00 passou sem aviso | Média | P1 |
| QA-04 | Não existe tipo “Outro”: só 7 categorias; demandas fora delas não têm onde ser pedidas | Média | P1 |
| QA-05 | Quantidade de fotos é opcional, mas rejeita o valor 0 | Baixa | P2 |
| QA-06 | Mensagens de validação genéricas; sem contador de caracteres nos textos livres | Baixa | P2 |
| QA-07 | Mensagem do grupo de checkboxes inconsistente entre tipos | Baixa | P2 |

**Veredito:** não liberar sem corrigir o QA-01.

## O que isso mostrou

- O defeito mais grave era de **integridade de dados**, não de aparência — e eu isolei a causa: retestei o mesmo cenário em Motion e Podcast com 50, 100 e 200, e lá os valores chegaram exatos. O problema está só na Cobertura de evento.
- A validação básica estava correta na maior parte: envio vazio, e-mail e telefone inválidos, datas no passado e campos condicionais foram bloqueados como deveriam.
- Documentei tudo em relatório profissional de 8 páginas, com passos para reproduzir, prioridade e sugestão de correção para cada defeito.

📄**Relatório completo:** [relatorio-qa-portal-produtora-v2.pdf](relatorio-qa-portal-produtora-v2.pdf) (8 páginas, 04/12/2026)

## Segunda rodada — Painel de gestão (área logada), v8.1.1

Depois do teste do portal, testei o painel completo com login: Visão geral, Recebidas, Demandas, Minhas demandas, Produção, Calendário, Conteúdos da IA, Materiais, Relatórios, Assistente IA, Integrações e o portal do solicitante. Foram **16 achados — 4 altos, 7 médios e 5 baixos** — sem enviar, criar, editar ou excluir nenhuma demanda real.

| ID | Achado | Severidade | Prioridade |
|---|---|---|---|
| D1 | Em janela de ~1023 px, o menu lateral sobrepõe o conteúdo do painel, cortando títulos e botões | Alta | P1 |
| D2 | Modal de tarefa da Produção não fecha (nem ×, nem Cancelar, nem Escape); só recarregando a página | Alta | P1 |
| D3 | Contagem de atrasadas diverge: Visão geral mostra 2 atrasadas, Relatórios mostra 0 | Alta | P1 |
| D4 | Acompanhar: consulta lenta, sem indicador de carregamento, e resultado sem título nem solicitante | Alta | P2 |
| D5 | “Comunicação Interna” duplicada nos filtros e nos relatórios (área é texto livre, sem lista controlada) | Média | P1 |
| D8 | “Limpar rascunho” segue sem funcionar — defeito já registrado na primeira rodada | Média | P2 |
| D9 | “Exportar CSV” não baixa nada nem dá retorno | Média | P2 |

**Veredito:** não liberar sem corrigir D1, D2 e D3.

📄 **Relatório completo da segunda rodada:** [`relatorio-qa-painel-produtora-v8.pdf`](relatorio-qa-painel-produtora-v8.pdf) (11 páginas, 04/12/2026)
## Reteste — Painel de gestão, V9.4.22 (15/12/2026)

Retestei o painel após as correções: os defeitos de 04/12 foram corrigidos, mas encontrei 13 novos defeitos. **Veredito:** não liberar até corrigir o defeito 1 — a duração da Live muda sozinha na revisão (\"1 hora\" vira \"15 minutos\", \"1h30\" vira \"1 hora\").

📄 **Relatório completo do reteste:** [`relatorio-qa-painel-produtora-reteste-2026-12-15.pdf`](relatorio-qa-painel-produtora-reteste-2026-12-15.pdf) (15/12/2026)

## Habilidades demonstradas

Teste exploratório e de caixa-preta · Casos de teste e cenários de borda · Validação de formulários e regras de negócio · Isolamento de defeito por reteste comparativo · Documentação de defeitos com severidade, prioridade e critério de reteste · Relatório profissional de QA
