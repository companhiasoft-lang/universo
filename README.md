# UNIVERSO V0.3 — Beta privada / White Edition

Atualização estática para o repositório `universo` já conectado à Vercel.

## Publicação
1. Faça backup da V0.2 (Configurações > Exportar backup JSON), caso tenha dados locais.
2. Extraia o ZIP e envie todos os arquivos extraídos à raiz do repositório existente, substituindo os anteriores. Não envie o ZIP.
3. Commit: UNIVERSO V0.3 - Private beta. A Vercel deve publicar automaticamente; confira Deployments.
4. Supabase: mantenha os cadastros públicos desativados e acesso anônimo desativado. O provedor Email deve estar habilitado. Use Authentication > Users > Add user > Create new user para criar uma conta de teste com e-mail próprio e senha forte; confirme manualmente o e-mail apenas para sua conta de teste, se essa opção aparecer.
5. Site URL e Redirect URL: https://universo-topaz.vercel.app/ (já configurados na etapa anterior).
6. Acesse o endereço publicado e entre com a conta criada. Crie um universo fictício; confira a tabela universes no Supabase e recarregue a página. Repita com uma segunda conta e confirme que nenhum registro da primeira aparece. Teste também as permissões RLS no servidor com usuários autenticados e anônimos antes de uso comercial.

## Escopo
Login por e-mail/senha, logout, recuperação de senha (depende de configuração e disponibilidade de envio de e-mails do Supabase), cadastros textuais de universos, personagens, locações, figurinos, vozes, direção de arte, temporadas, episódios e regras. Compilação manual de contexto; sem IA integrada. O banco relacional das etapas 05 e 07 deve estar criado. Usa Supabase JS v2 via CDN, a chave pública do projeto e as políticas RLS existentes. Não contém chaves administrativas.

Arquivos de mídia, migração/importação do protótipo local, histórico de atividade persistente, automação, assinaturas, paginação para grandes bases e publicação aberta ainda não implementados. A V0.2 e seus registros locais não são apagados nem migrados. O JSON exportado da V0.3 inclui os registros carregados, não é backup integral do banco ou arquivos. O serviço de e-mail padrão do Supabase tem restrições; SMTP próprio pode ser necessário antes de liberar recuperação para clientes.

## Validação
Sintaxe JavaScript verificada com Node. Teste da interface em Chromium, com backend simulado, incluindo login, criação de universo, personagem, temporada e episódio, compilação de contexto, logout e segunda conta. Não houve teste de autenticação, envio de e-mail, RLS ou gravação contra o servidor real. Faça os testes acima antes de usar informações reais.
