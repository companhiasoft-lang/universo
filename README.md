# UNIVERSO V0.7 — Itens do seu universo

Beta privada, sem cobrança e sem API de geração. Atualiza a V0.6 preservando a identidade White Edition e as funcionalidades de produção.

## Instalação

1. Faça backup dos metadados em Configurações e baixe separadamente as mídias importantes. O JSON não contém arquivos binários.
2. No Supabase, execute `Universo_V07_Migracao.sql` (arquivo separado). Requer V0.6 já instalada. Resultado: `item_export_quota` e `universe_items`, ambas com rowsecurity true. A migração adiciona duas tabelas e funções; não apaga registros existentes. Execute o SQL antes de publicar a interface, que consulta a nova tabela no carregamento.
3. Extraia o ZIP e envie seu conteúdo à raiz do GitHub existente, preservando `assets/`. Não envie o ZIP nem o SQL ao repositório. Commit: `UNIVERSO V0.7 - Private Collection`. Confira a implantação na Vercel e faça Ctrl+F5.

## Itens do seu universo

Abra um universo > Itens do seu universo. Cadastre nome, categoria (Personagens, Figurinos, Cenários, Objetos), descrição, prompt visual, regras de identidade/continuidade e opcionalmente selecione uma imagem PNG/JPEG/WebP já armazenada nesse universo. Novas imagens devem ser cadastradas primeiro nas referências gerais ou nas fichas existentes. A coleção é manual nesta beta; não gera novidades por IA e não trava identidade em geradores externos. Os itens são ordenados por data de criação. Edite, filtre, consulte ou exclua uma ficha; excluir item não remove a imagem original. Excluir universo remove os itens por cascata e mantém a cota diária da conta.

Baixar ficha emite um HTML autocontido com dados da ficha, estética do universo, ID da emissão, ID da conta, data e imagem opcional com marca d'água (JPEG até 1600 px). Abre offline no navegador. Não inclui arquivo original sem marca, áudio, vídeo ou modelo 3D. Não é certificado de propriedade intelectual. A cota de teste é 5 emissões por conta/dia, às 00h no horário de Brasília. Contabiliza a emissão no servidor, não o sucesso de salvar o arquivo; se a conexão cair após emitir, pode gastar uma unidade. A cota vale para fichas oficiais da nova aba, não para downloads da biblioteca anterior. O conteúdo exibido pode ser copiado; não é DRM. A marca d'água na tela é apenas dissuasória; o navegador e o sistema operacional podem capturar a tela. O arquivo HTML e a imagem são modificáveis. Não há bloqueio absoluto de prints, verificação de pagamento nem emissão criptograficamente assinada.

## Segurança e testes

As novas tabelas usam RLS. A função de emissão valida auth.uid(), propriedade do universo e referência; a cota é atômica e não gravável diretamente por authenticated. A leitura das imagens usa o Storage privado existente. JavaScript passou em node --check; teste de interface em Chromium com dados/RPC simulados: navegação, filtros, abertura/edição da ficha, emissão HTML, 5 emissões e mensagem de limite. Não houve execução do SQL no PostgreSQL remoto nem teste de upload/download de imagem real nesta versão. Antes de clientes, testar duas contas, concorrência de emissões, falhas de rede, imagens, exclusão e políticas; implementar catálogo de curadoria/geração, direitos/licenças e pagamento. Sem cobrança nova de API, sujeito às franquias existentes da infraestrutura.

---

## Histórico V0.6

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
