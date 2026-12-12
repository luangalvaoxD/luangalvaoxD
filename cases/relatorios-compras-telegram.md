# Bot Telegram e relatórios de compras

> Estudo de caso. Código-fonte, credenciais e dados da empresa não são publicados.

Automação que transforma dados de compras e vendas em **relatórios PDF** para análise. Os relatórios
apresentam indicadores por **fornecedor, comprador e categoria**, comparativos de **compra e venda por
produto** e a **situação dos pedidos**.

## O problema

Quem compra recebe planilha, confere número, monta gráfico e manda no grupo. O relatório chega tarde e, muitas
vezes, com dado de ontem sem avisar — pior que não ter relatório é ter relatório que parece atual e não é.

## Como funciona

```
banco (compras, vendas, pedidos)
        │
        ▼
consulta + agregação ──► checagem da atualidade da carga
        │                        │
        ▼                        ▼
montagem do PDF (indicadores, comparativos, situação dos pedidos)
        │
        ▼
envio por Telegram
```

O fluxo informa a **janela analisada** em todo relatório e **sinaliza quando a carga de dados está
atrasada**, para contextualizar o resultado antes de qualquer decisão. Indicadores e comparativos são
agregados no banco, não na planilha: o mesmo número para todo mundo.

## Tecnologias

Node.js · Python · PostgreSQL · Telegram · geração de PDF

## Foco

Automatizar consultas e apresentar dados de negócio em relatórios claros.

## Capturas de tela

Exemplos de relatório entram em `docs/` **com números fictícios** — nenhum recorte real da empresa.
Enquanto isso, o resumo visual está no [portfólio](https://luangalvaoxd.github.io).

## Segurança e dados

- Repositório sem dados reais: nenhuma base, nenhum recorte de venda, nenhuma credencial.
- Sem `.env` versionado; configuração por variável de ambiente.
- Entrega restrita ao chat autorizado da equipe.

## Limites

- Não faz previsão de demanda; entrega leitura do período.
- Não substitui fechamento contábil.

## O que eu faria a seguir

1. Agendamento por perfil: cada comprador recebe o recorte da sua categoria.
2. Histórico comparativo mês a mês no próprio PDF.
3. Teste de contrato nas consultas, para falhar alto quando o esquema muda.

## Autor

Luan Cardoso Barros Galvão — [portfólio](https://luangalvaoxd.github.io) · luangalvao.data@gmail.com
