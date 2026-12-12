# Escala Frente de Loja

> Estudo de caso. Código, banco e dados de colaboradores não são publicados.

Sistema web para apoiar a organização das escalas das equipes de loja. Centraliza informações de lojas,
turnos e horários e ajuda a analisar a **cobertura da equipe ao longo do dia**. O projeto também explora
sugestões de folga com IA, mantendo **validações determinísticas** para as regras importantes da escala.

## O problema

Escala de loja costuma viver em planilha: cada gerente mantém a sua, ninguém enxerga o buraco de cobertura
às 14h de sábado, e folga é negociada no grupo. O custo aparece no atendimento — fila em um horário e gente
parada em outro.

## Como funciona

```
interface web (Vite)
      │
      ▼
API Python (FastAPI)
      ├── lojas, turnos e horários
      ├── cobertura por faixa do dia
      └── sugestão de folga (IA) ──► validação de regras ──► escala
      │
      ▼
Supabase (PostgreSQL)
```

A IA propõe a folga; o código valida jornada, mínimo por turno e sobreposição antes de qualquer coisa virar
escala. Uma fonte para todas as lojas, no lugar de planilhas paralelas por unidade.

## Tecnologias

Vite · FastAPI · Python · Supabase

## Foco

Gestão de escalas, análise de cobertura e apoio à tomada de decisão.

## Capturas de tela

As telas são publicadas com **dados fictícios** e sem identificação de pessoa. Enquanto as imagens não
entram em `docs/`, o resumo visual está no [portfólio](https://luangalvaoxd.github.io).

## Segurança e dados

- Nenhum dado de colaborador no repositório: nome, matrícula, jornada e loja ficam no banco do cliente.
- Sem credencial versionada; configuração por variável de ambiente.
- Acesso à aplicação exige autenticação.

## Limites

- Não há medição de ganho de produtividade; a métrica é cobertura antes/depois.
- A sugestão não substitui acordo de trabalho nem convenção coletiva.

## Autor

Luan Cardoso Barros Galvão — [portfólio](https://luangalvaoxd.github.io) · luangalvao.data@gmail.com
