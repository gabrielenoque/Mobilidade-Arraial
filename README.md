# Gestão Urbana OS · Mobilidade Urbana de Arraial do Cabo

Site da Secretaria de Mobilidade Urbana: ordens de serviço, Acesso ao Pontal, Trânsito Livre, usuários e backup.

- Endereço: https://mobilidade-arraial.web.app (tela de login; só entra quem o administrador cadastrou)
- Consulta pública do QR Code: https://mobilidade-arraial.web.app/v?c=CODIGO (mostra VÁLIDA, VENCIDA, REVOGADA ou NÃO RECONHECIDA, sem nome do motorista)

## Arquivos

| Arquivo | O que é |
|---|---|
| `public/index.html` | O sistema completo (um único arquivo). É aqui que ficam as mudanças. |
| `public/v.html` | Página que o QR Code abre. |
| `firestore.rules` | Regras de segurança do banco. |
| `firebase.json`, `.firebaserc` | Configuração do Firebase Hosting e do banco. |
| `.github/workflows/publicar.yml` | Publica o site sozinho a cada atualização na branch `main`. |

## Configuração única (uma vez só)

1. **Administrador**: Firebase Console › Authentication › Começar › Email/senha › ativar. Na aba Usuários, adicionar `Secmobilidadeurbana@gmail.com` com uma senha que só você saiba. No primeiro login, o sistema cria o perfil de administrador sozinho.
2. **Publicação automática**:
   1. Google Cloud Console › IAM e administrador › Contas de serviço (projeto `mobilidade-arraial`) › Criar conta de serviço, nome `github-deploy`, papel **Administrador do Firebase**.
   2. Nessa conta › Chaves › Adicionar chave › JSON. Um arquivo é baixado.
   3. GitHub › este repositório › Settings › Secrets and variables › Actions › New repository secret, nome `FIREBASE_SERVICE_ACCOUNT`, valor = o conteúdo inteiro do arquivo JSON.
   4. GitHub › Actions › "Publicar site" › Run workflow.
3. Depois disso, toda atualização enviada para `main` publica o site e as regras sozinha.

Não coloque a chave JSON em nenhum arquivo do repositório. A `apiKey` do Firebase Web que aparece em `public/index.html` é um identificador público, não um segredo; a proteção dos dados está nas regras do `firestore.rules`.

## Segurança

- Dados (OS, autorizações, usuários, registro de atividades) ficam no Firestore e só são lidos ou gravados por usuários ativos.
- Só o administrador cria usuários, muda perfis e altera configurações.
- O registro de atividades não pode ser editado nem apagado.
- A consulta do QR lê um registro de cada vez e nunca lista todos.
