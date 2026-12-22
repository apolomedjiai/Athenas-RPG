# Athenas RPG — versão online inicial

## Conteúdo
- `index.html`: interface web inicial com conexão ao Supabase, cadastro/login, fichas, missões e organizações.
- `CONFIGURACAO.md`: instruções de configuração.

## Importante
Esta é uma primeira versão funcional, ainda não é a plataforma completa. A conta de usuário é criada como `player`. A promoção do primeiro usuário a `master` deve ser feita manualmente no Supabase, depois do cadastro, usando o SQL indicado em CONFIGURACAO.md. Não publique chaves secretas.

## Publicação
O site é estático e pode ser publicado pela Vercel ou GitHub Pages. Para Vercel, importe este repositório privado e use as configurações padrão de site estático; o arquivo inicial é `index.html`.
