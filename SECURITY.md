# Segurança

Este perfil publica **estudos de caso**, não código de produção. A regra é simples: nada que pertença a
cliente, empresa ou pessoa entra em repositório público.

## O que nunca é publicado

- Credenciais de qualquer tipo: chaves de API, tokens, senhas, strings de conexão, certificados.
- Arquivos `.env` (só `.env.example`, quando existe, e sem valor real).
- Dados de cliente ou empresa: dumps de banco, planilhas, recortes de venda, estoque, preço, nome de
  fornecedor, nome de colaborador, matrícula, jornada.
- Capturas de tela com dado identificável. Print publicado passa por anonimização antes.
- Nome de terceiros em contexto comercial (cliente, empregador, fornecedor) quando não houver autorização.

## Como o código é tratado

Projetos que rodam em ambiente real têm o **código em repositório privado**. O repositório público traz:

- qual problema o projeto resolve;
- arquitetura em alto nível (sem detalhe que permita reconstruir o acesso);
- decisões técnicas e o motivo de cada uma;
- limites conhecidos — inclusive o que não foi medido.

## Reportar um problema

Se você encontrar qualquer exposição indevida (credencial, dado pessoal, informação de cliente) em um
destes repositórios, escreva para **luangalvao.data@gmail.com**. O conteúdo é removido e a credencial
rotacionada o mais rápido possível.

## Práticas aplicadas no dia a dia

- Segredos fora do versionamento, por variável de ambiente.
- Ferramentas expostas a modelos de linguagem são **somente leitura** sempre que possível.
- Anexo e conteúdo externo são tratados como dado, nunca como instrução.
- Serviços internos escutam em `127.0.0.1` até haver autenticação e auditoria.
- Ao publicar um case, o texto é relido procurando marca, número e caminho interno antes do push.
