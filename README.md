# Aprende Fácil — aplicação local

## Requisitos

- Node.js e npm.
- XAMPP com o serviço MySQL/MariaDB ativo.
- phpMyAdmin incluído no XAMPP.
- Para abrir o phpMyAdmin pelo endereço local, inicie também o Apache do XAMPP.

## Preparação local

1. Inicie o serviço MySQL no XAMPP.
2. Na primeira instalação, gere as credenciais locais uma única vez:
   `npm.cmd run credentials:generate`. Não execute novamente se `.env` e
   `CREDENCIAIS_LOCAIS.txt` já existirem.
3. Instale as dependências:
   `npm.cmd install`
4. Provisione o banco e o usuário limitado da aplicação:
   `npm.cmd run db:provision`
5. Crie o administrador inicial (a senha será gravada no banco com bcrypt):
   `npm.cmd run admin:bootstrap`
6. Valide o acesso da aplicação:
   `npm.cmd run db:check`
7. Inicie a API:
   `npm.cmd start`

A API e o front-end estão disponíveis em `http://127.0.0.1:3000`. O servidor
escuta somente em `127.0.0.1`; `GET /api/health` valida a conexão ao banco.
Importar `database/schema.sql` pelo phpMyAdmin também cria o banco e as tabelas.
O script `db:provision` executa esse mesmo esquema e cria
`aprende_facil_app@127.0.0.1` com privilégios limitados a `SELECT`, `INSERT`,
`UPDATE` e `DELETE` no banco `aprende_facil`.

### Endereços locais

- Sistema: `http://127.0.0.1:3000`
- Verificação da API: `http://127.0.0.1:3000/api/health`
- phpMyAdmin: `http://127.0.0.1/phpmyadmin/`
- Banco de dados: `aprende_facil` (charset `utf8mb4`)

No PowerShell do Windows, use `npm.cmd` para evitar restrições locais de
execução do wrapper `npm.ps1`.

## Interface e dados

O front-end usa HTML semântico, CSS separado e módulos ES de JavaScript puro.
O Express serve os arquivos de `client/`; as telas consomem a API com Fetch e
não incluem dados de demonstração. Os registros aparecem após serem cadastrados
por uma conta autorizada. A aplicação inclui painéis por perfil, gestão de
usuários e treinamentos, instruções, avaliações, aprendizagem, simulador
guiado, matriz de habilidades, relatórios, perfil e configurações.

As sessões usam cookie `HttpOnly`, token CSRF e expiração armazenada no MySQL.
O endpoint de login limita tentativas e as senhas de usuários são verificadas
com bcrypt. `npm run db:provision` usa somente `CREATE DATABASE/TABLE IF NOT
EXISTS`; não apaga nem recria os registros existentes.

Administradores podem manter usuários e áreas, editar/publicar/arquivar
treinamentos, cadastrar etapas e instruções, configurar avaliações e critérios
de aprovação, atribuir treinamentos e consultar tentativas nos relatórios.
Resultados históricos impedem alterações ou exclusões que mudariam sua
interpretação. PDFs, imagens JPEG/PNG/GIF/WebP e vídeos MP4/WebM de até 100 MB
são validados pelo conteúdo e guardados em `storage/media`, fora de `client/`;
esse diretório é ignorado pelo Git e os downloads exigem autorização.

A jornada do operador tem seis etapas: introdução, aprendizado visual,
identificação de elementos, simulação prática, avaliação e resultado. Para
publicar um treinamento, prepare pelo menos uma etapa, uma IT publicada, uma
atividade formativa publicada vinculada à IT e uma avaliação publicada com
questões. A avaliação pode ser publicada enquanto o treinamento ainda está em
rascunho; publique o treinamento depois de preparar esses conteúdos. Mídias
visíveis aos operadores devem estar vinculadas a uma IT publicada. Arquivos
marcados como demonstrativos recebem essa identificação na jornada.

Atividades formativas são cadastradas no detalhe do treinamento. O servidor
valida e persiste cada resposta e apresenta o feedback associado à IT, sem
misturar essas respostas com as notas oficiais. O progresso das seis etapas e
os resultados de avaliação ficam associados ao operador autenticado; as notas
oficiais são calculadas no servidor e não podem ser alteradas pela interface.

O simulador pode ser configurado no detalhe do treinamento por administradores
e instrutores. Cada ponto interativo exige vínculo com uma IT publicada,
pergunta, alternativas, feedback e posição na estação SVG. As atividades
abrangem componentes, EPIs, sinalizações, riscos, associações e sequência de
aprendizagem, com dificuldade básica, intermediária ou avançada. Respostas e
versões da IT consultada são registradas para revisão; não geram pontuação
oficial. A ilustração é genérica, não aciona nem representa máquinas reais e
nunca substitui instruções aprovadas, autorização de trabalho ou supervisão
presencial. Pontos com respostas registradas ficam bloqueados para edição, a
fim de preservar o histórico.

## Matriz de habilidades e relatórios

Associe cada competência a um ou mais treinamentos na tela da matriz e defina
o nível requerido de 1 a 5. As linhas da matriz são formadas pelas atribuições
reais desses treinamentos; níveis validados registram operador, competência,
área e treinamento de origem. O estado considera a matrícula, o resultado
avaliativo mais recente e o nível validado: “Necessita de reforço” indica
reprovação ou nível abaixo do requisito; “Concluído” exige treinamento
concluído, aprovação quando houver avaliação e nível requerido validado. Sem
validação, uma matrícula concluída permanece “Em desenvolvimento”.

Os filtros de operador, área, treinamento e período estão disponíveis para a
equipe responsável; operadores veem somente os próprios dados. Na matriz, o
período usa a data de atribuição. Nos relatórios, matrículas usam atribuição,
avaliações usam a data de correção/envio e competências usam a data da
validação. A taxa de aprovação é calculada sobre tentativas corrigidas; a
incidência de erros usa respostas corrigidas; a evolução lista avaliações
corrigidas por data, sem interpolar resultados. Os CSVs exportam as linhas
filtradas diretamente dessas consultas, incluindo cabeçalho UTF-8 e proteção
contra fórmulas de planilhas.

## Credenciais e acesso administrativo

`.env` e `CREDENCIAIS_LOCAIS.txt` ficam na raiz do projeto e são ignorados pelo
Git. O diretório `client` é o único previsto para conteúdo público. Não copie
esses arquivos para dentro dele. O gerador recusa sobrescrever credenciais
existentes; reinicializações preservam os mesmos valores.

Os três acessos locais são:

- MySQL administrativo: usuário `root`; a configuração verificada do XAMPP
  aceita senha vazia. Ela não foi alterada. O formulário de cookie do
  phpMyAdmin recusa esse login sem senha.
- MySQL da aplicação: usuário `aprende_facil_app`, limitado ao banco
  `aprende_facil`.
- Administrador do site: usuário configurado em `ADMIN_USERNAME` (na instalação
  atual, `admin`).

As senhas geradas e persistidas devem ser consultadas localmente em
`CREDENCIAIS_LOCAIS.txt` e `.env`; elas não são copiadas para este README para
evitar publicar credenciais. O arquivo de credenciais está na raiz do projeto,
fora de `client/` e protegido pelo `.gitignore`.

O phpMyAdmin foi alterado para autenticação por cookie, com `AllowNoPassword`
desativado e sem usuário, senha ou conta de controle gravados no arquivo de
configuração. O login da conta `aprende_facil_app` foi testado e fica sujeito
aos privilégios limitados dela. A configuração anterior foi preservada em
backup fora da pasta pública:
`C:\Users\Pedro\AppData\Local\AprendeFacil\backups\phpMyAdmin-config.inc.php.2026-12-03T03-13-59-625Z.bak`.

Não altere a senha do MySQL root sem autorização explícita e backup prévio.

## Estrutura do projeto

```text
client/                   HTML, CSS e JavaScript puro do front-end
  assets/css/             tokens, layout, componentes e páginas
  assets/js/              cliente Fetch, componentes, interações e páginas
database/schema.sql       esquema MySQL e relacionamentos
scripts/                  geração única das credenciais locais
server/src/
  config/                 conexão MySQL
  lib/                    utilitários HTTP, CSV e progresso do operador
  middleware/             sessão, autenticação, autorização e CSRF
  routes/                 rotas modulares da API
  scripts/                provisionamento, verificação do banco e bootstrap
storage/media/            arquivos enviados; fora da pasta pública
.env                      configuração local ignorada pelo Git
.env.example              modelo sem senhas
CREDENCIAIS_LOCAIS.txt    credenciais locais ignoradas pelo Git
```

O esquema cobre usuários, áreas, treinamentos, etapas, Instruções de Trabalho,
mídias, avaliações, questões, alternativas, tentativas e respostas,
competências, matriz de habilidades, conquistas, histórico, sessões,
progresso, atividades formativas, simulador e configurações.

## Auditoria e resultados verificados

Verificações realizadas nesta instalação:

- Inicialização do servidor temporário de auditoria e `GET /api/health` com
  banco conectado; o servidor principal em `127.0.0.1:3000` também respondeu
  `200` durante os testes.
- Persistência após reinício: uma área temporária foi criada pela API, o
  servidor de auditoria foi encerrado e iniciado novamente, e a área foi
  recuperada do MySQL antes de ser removida.
- `npm.cmd run db:check`: MariaDB/MySQL `10.11.19-MariaDB`, banco
  `aprende_facil` e `utf8mb4`.
- `node --check` passou nos 30 arquivos JavaScript do projeto; `php -l`
  passou para `C:\xampp\phpMyAdmin\config.inc.php`.
- Login, sessão, logout, CSRF, rota inexistente, papéis e revogação de sessão
  foram exercitados pela API. A conta de operador desativada perdeu a sessão e
  voltou a autenticar após reativação.
- CRUD de operadores, áreas, treinamentos, etapas e instruções; validação de
  critérios de aprovação; publicação e atribuição de treinamento foram
  exercitados com registros temporários.
- Upload de um PDF de teste, validação do conteúdo, download protegido e
  exclusão do arquivo foram exercitados. As fixtures e o arquivo temporário
  foram removidos.
- Jornada do operador: sequência das seis etapas, feedback incorreto e correto,
  tentativa do simulador, cálculo da nota no servidor, aprovação, progresso,
  resultado e histórico foram verificados com conteúdo explicitamente
  demonstrativo.
- Matriz: filtros combinados, estado inicial e estado concluído após validação
  foram verificados. Relatórios: matrículas, conclusões, tentativas corrigidas,
  aprovações, taxa de aprovação e filtros por período foram conferidos com
  fixtures temporárias.
- Os cinco CSVs de relatórios e o CSV da matriz responderam com `200`, tipo
  `text/csv` e BOM UTF-8 verificado nos bytes. Os endpoints de exportação foram
  exercitados; não foi feito um teste manual em todos os aplicativos de
  planilha.
- No navegador integrado, as páginas de relatórios, matriz, treinamentos,
  instruções, avaliações e perfil carregaram sem erro de console. A navegação
  da sidebar, menu móvel, restrição de rota por papel e logout foram testados.
  Em viewport móvel de 375 px não houve overflow horizontal.
- phpMyAdmin abriu com formulário de autenticação; a conta da aplicação foi
  aceita e o root sem senha foi recusado. As credenciais de root não foram
  alteradas.

O pacote não define um script `test`; os fluxos de API desta auditoria foram
executados como testes de integração locais com fixtures temporárias. A
responsividade foi conferida no navegador integrado em um viewport móvel, não
em todos os dispositivos ou navegadores. As senhas reais permanecem apenas nos
arquivos locais ignorados pelo Git. Verifique `CREDENCIAIS_LOCAIS.txt` antes de
usar os acessos.

Não foram identificadas funcionalidades pendentes nas rotas exercitadas. Esta
auditoria não substitui uma suíte automatizada contínua: não foi feita uma
matriz completa de navegadores/dispositivos, e formatos de upload diferentes
de PDF não foram exercitados nesta rodada.
