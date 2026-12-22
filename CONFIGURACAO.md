# Configuração do Athenas RPG

1. Publique `index.html` em uma hospedagem estática.
2. Abra o site publicado. Na tela inicial, informe:
   - Project URL: Supabase > Project Settings > API Keys (URL do projeto também aparece na página principal).
   - Publishable key: Supabase > Project Settings > API Keys > Publishable key.
3. Nunca use `Secret key`, `service_role` ou senha do banco no navegador.
4. Cadastre sua conta pelo site e confirme o e-mail, se o Supabase solicitar.
5. Para transformar a sua conta em mestre, abra o SQL Editor do Supabase e execute, substituindo pelo e-mail exato da sua conta:

```sql
update public.profiles
set role = 'master'
where id = (
  select id from auth.users
  where email = 'SEU-EMAIL-AQUI'
);
```

Execute essa promoção somente para a conta do proprietário. Não compartilhe credenciais.

## Atenção sobre segurança
As políticas RLS da primeira instalação protegem fichas por proprietário e restringem operações administrativas a `master`. Revise as políticas antes de convidar jogadores. A tela de configuração guarda a URL e a chave pública no armazenamento local do navegador; a chave pública só é segura quando as políticas RLS estão corretas.
