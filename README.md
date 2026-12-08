UNIVERSO V0.2 — Future Archive / White Edition

TESTE LOCAL
Abra Universo_V02.html (arquivo avulso, com imagens incorporadas) no Chrome.
A versão do pacote também funciona extraindo todos os arquivos e abrindo index.html.
Clique em Acessar plataforma. Os dados ficam no IndexedDB do navegador.
Use Configurações > Exportar backup JSON na V0.1 antes de migrar.
Na V0.2 use Importar backup JSON. Não há sincronização entre origens.

PUBLICAÇÃO (DEMONSTRAÇÃO ESTÁTICA)
1. Extraia este ZIP. Crie um repositório GitHub privado, por exemplo universo.
2. Envie index.html, assets/ e este README.md para a raiz do repositório.
3. Na Vercel, importe o repositório, escolha Framework Preset Other; sem build, sem instalação de dependências e raiz como diretório de saída (ou padrão para HTML estático).
4. Deploy e verifique a página inicial e o botão Acessar plataforma.

LIMITES
Sem login real, servidor, Supabase, pagamentos, integração de IA ou envio automático.
O estúdio monta contexto textual manual, não gera prompts via IA.
O acesso ao protótipo não é autenticação. Não publique dados de clientes nem use como produto comercial antes de implementar segurança, autorização, políticas de armazenamento e termos.
A Vercel Hobby é para uso pessoal não comercial; confirme o plano adequado antes de uso comercial.
Confirme as licenças das duas imagens enviadas antes da divulgação comercial.
Próxima etapa: autenticação, banco e armazenamento isolados por usuário, depois motor de IA.
