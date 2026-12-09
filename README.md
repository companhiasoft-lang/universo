# UNIVERSO V0.6 — Production Workspace

Beta privada. Mantém a White Edition da V0.5, autenticação Supabase, referências privadas e cadastros existentes. Não utiliza API de IA, conectores ou créditos de geração.

## Atualizar

1. Antes de alterações, exporte os metadados em Configurações e baixe separadamente arquivos importantes. O JSON não inclui os arquivos binários nem é uma restauração automática.
2. Execute o arquivo separado `Universo_V06_Migracao.sql` no SQL Editor do projeto Supabase já existente. Ele acrescenta apenas a coluna `production_selection` (JSONB) em episodes e scenes. As tabelas, RLS e Storage existentes permanecem. Resultado esperado: duas linhas, episodes e scenes.
3. Envie os arquivos extraídos deste ZIP para a raiz do repositório existente. Não envie o ZIP nem o SQL. Mantenha `assets/`. Faça commit e confira o deploy automático na Vercel.
4. Atualize o navegador (Ctrl+F5), entre na conta de teste e abra um universo.

## Produção

Temporadas e episódios: abra uma temporada ou use Novo episódio na lista. Abra o episódio, selecione elenco, figurinos, vozes e uma locação padrão. Cadastre cenas com ordem numérica, ação inicial, diálogo identificado, duração, câmera e notas. Abra cada cena para anexar arquivos próprios ou substituir as referências herdadas do episódio. Edite números para ordenar (números devem ser únicos por episódio; use um número livre ao trocar posições).

Montar prompts-base gera dois textos por cena, com dados selecionados, regras ativas, memória narrativa dos episódios anteriores e lista de referências. Copie ou exporte TXT; baixe as mídias necessárias individualmente e anexe manualmente ao Muse ou Flow. O compilador não interpreta automaticamente roteiros, não gera mídia, não chama modelos e não garante fidelidade facial/sonora. Revise dados ausentes, duração e instruções.

## Exclusão

A V0.5 bloqueava a exclusão de universos com arquivos. A V0.6 pede confirmação, lista os objetos privados da pasta usuário/universo e os metadados associados, remove os objetos e só então exclui o universo pelo banco. As chaves estrangeiras ON DELETE CASCADE da estrutura original removem os registros associados. A operação não é transacional entre Storage e PostgreSQL: uma falha parcial pode remover alguns arquivos mantendo o universo. Antes de excluir, baixe os arquivos e feche outras abas/dispositivos do mesmo usuário; não faça uploads simultâneos. Em caso de erro, confira os dados e arquivos antes de repetir. O status Pausado permite manter o projeto sem excluí-lo. A posição na lista é recalculada, mas os códigos UNI são preservados como identificadores estáveis.

## Testes e limitações

JavaScript validado com node --check. Fluxo testado no Chromium com Supabase simulado: login, universo, personagem com referência, locação, temporada, episódio, seleção, cena com herança e substituição de elenco, compilação, exclusão de um universo com arquivo preservando outro. O teste simula o comportamento das chaves estrangeiras; não é validação do banco remoto. A migração ainda precisa ser executada pelo proprietário e o deploy/testes reais realizados. Políticas RLS e Storage devem ser testadas com duas contas antes da abertura pública. A seleção guarda IDs em JSON, e o compilador resolve somente registros do universo atual; se um registro for removido, revise as seleções. Nenhum segredo de API foi acrescentado.
