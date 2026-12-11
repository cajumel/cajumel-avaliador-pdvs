# Cajumel | Avaliador de PDVs

Aplicação para avaliar e priorizar pontos de venda da Cajumel.

Acesse: https://cajumel.github.io/cajumel-avaliador-pdvs/

## Acesso e dados

- Login por e-mail e senha, sem confirmação por e-mail.
- Cadastro restrito a e-mails autorizados, com convite individual gerenciado no Supabase.
- Recuperação de senha por código único, substituído após cada uso.
- Avaliações salvas no Supabase, compartilhadas entre contas ativas.
- Rascunhos locais separados por conta; confirmação de salvamento somente após resposta do banco.
- Papéis e autorização gerenciados diretamente no banco, sem painel administrativo no aplicativo.
- Exportação JSON/CSV e importação de backup disponíveis no aplicativo.

O HTML contém código, estilos e logotipo. A autenticação e o banco precisam estar configurados no Supabase. Nenhuma chave administrativa faz parte do HTML.

## Publicação

GitHub Pages: branch main, pasta / (root). A aplicação usa rotas hash para login, cadastro e recuperação. O repositório publica o HTML compilado. Os scripts administrativos e códigos de convite/recuperação devem permanecer fora do site.

Esta atualização foi validada com 77 testes automatizados, TypeScript e build de produção. O cadastro da conta deve ser concluído pela própria pessoa no aplicativo.
