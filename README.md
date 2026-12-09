# UNIVERSO V0.4 — Visual & Audio Memory / Private Beta

Atualização do repositório existente `universo`, conectado à Vercel. Mantém a interface White Edition, autenticação e cadastros da V0.3. Não exige recriar o banco ou o projeto.

## Instalação
1. Exporte os dados atuais em Configurações > Exportar dados JSON (não é backup completo de arquivos nem do servidor).
2. No Supabase, mantenha o bucket `universo-assets` privado e a política `universo_assets_owner_access` da etapa 12.2 ativa. As 12 tabelas, incluindo `assets`, devem estar disponíveis, com RLS. Não habilite cadastros públicos nesta fase.
3. Extraia o ZIP. Envie os arquivos à raiz do repositório existente, preservando a pasta `assets` com as imagens do site. Substitua index.html, app.js, cloud.js e README.md; adicione media.js. Não envie o ZIP. Commit: UNIVERSO V0.4 - Visual and Audio Memory.
4. Confira o deploy na Vercel, acesse https://universo-topaz.vercel.app/ e pressione Ctrl+F5. Entre com a conta já cadastrada. Feche abas antigas da V0.3, especialmente antes de excluir registros.

## Upload e teste
Abra um universo, depois Personagens > Novo registro (ou Abrir um personagem existente). Salve a ficha. Em Referências e arquivos > Adicionar arquivo, selecione a categoria e um arquivo. A galeria registra o arquivo na tabela `assets` e o conteúdo no bucket privado, com caminho usuário/universo/categoria/registro/UUID.ext. A capa e a referência principal precisam ser removidas explicitamente antes de substituir. Outros slots aceitam várias referências, uma por envio. A galeria geral Arquivos também permite baixar e remover.

São aceitos formatos comuns de imagem, áudio e vídeo, até 50 MB por arquivo (sujeito aos limites do projeto). A lista de MIME do frontend está em media.js; restrições no servidor devem ser configuradas no bucket antes de liberar para clientes. Não são aceitos HTML ou SVG pelo formulário. O envio padrão de arquivos grandes pode falhar em conexões instáveis; upload retomável ainda não foi implementado. A reprodução depende do codec suportado pelo navegador. Prévia usa URL assinada por 10 minutos; use Atualizar prévias ou recarregue a página. Quem obtiver a URL poderá usá-la até expirar. Download usa a sessão autenticada.

Teste com arquivos fictícios: imagem PNG/JPG e áudio MP3/WAV. Confira a galeria, atualize a página, teste download e remoção. No Supabase, confira a tabela `assets` e o bucket. Crie uma segunda conta de teste; confirme que não vê o universo nem os arquivos da primeira e teste tentativas diretas de leitura/escrita entre contas e sem autenticação no servidor. Não exponha tokens ou senhas. Não libere clientes até esses testes passarem.

## Limitações e segurança
A V0.4 preserva o banco existente e não migra dados locais da V0.2. O aplicativo bloqueia exclusão de registros com referências cadastradas até que os arquivos sejam removidos. Storage e PostgreSQL são operações separadas: em falhas de rede, abas antigas, exclusão direta pelo painel ou concorrência ainda podem surgir arquivos órfãos; limpeza/reconciliação no servidor e controles adicionais serão necessários antes de comercialização. Não exclua registros diretamente no banco que ainda tenham arquivos. Não compartilhe URLs assinadas. JSON não exporta URLs temporárias nem os binários. Não há IA integrada nem automação. O carregamento não tem paginação para grandes acervos.

## Validação
Sintaxe JavaScript verificada com Node; teste em Chromium com Supabase simulado: login, cadastro de universo e personagem, envio de imagem e áudio (dados de teste), vínculo dos metadados, recarga, bloqueio de exclusão, download, remoção e troca de conta. Não testamos decodificação real dos arquivos, rede real, Storage real, RLS no servidor nem recuperação de e-mail. O deploy precisa ser realizado pelo titular do repositório.
