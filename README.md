# Gestão Urbana OS · Mobilidade Urbana de Arraial do Cabo

- `app/gestao-urbana-os.html`: cópia versionada do app (publicado como artifact no Claude).
- `public/index.html`: página de **consulta pública do QR Code** (abre em `https://mobilidade-arraial.web.app/v?c=CODIGO` e mostra VÁLIDA, VENCIDA, REVOGADA ou NÃO RECONHECIDA, sem nome do motorista).
- `firestore.rules`: regras do banco. Qualquer pessoa lê **um** registro pelo código; ninguém lista todos; só a conta `sistema@mobilidade-arraial.app` grava.
- `firebase.json` / `.firebaserc`: configuração do Firebase Hosting e das regras.

## Como publicar (uma vez)

1. **Criar a conta do sistema**: Firebase Console › Authentication › Começar › Email/senha › ativar › aba Usuários › Adicionar usuário: `sistema@mobilidade-arraial.app` e uma senha forte (guarde a senha).
2. **Publicar página e regras** (no computador, com Node.js instalado):
   ```
   npm install -g firebase-tools
   firebase login
   git clone https://github.com/gabrielenoque/mobilidade-arraial
   cd mobilidade-arraial
   firebase deploy --only hosting,firestore:rules
   ```
3. **Ligar o app**: no app, Configurações › Consulta pública do QR: informe `sistema@mobilidade-arraial.app` e a senha › "Salvar e sincronizar tudo".

Depois disso, cada autorização emitida, revogada, reativada ou excluída atualiza a consulta sozinha.

Este repositório não contém senhas nem dados de usuários. A `apiKey` do Firebase Web é um identificador público, não um segredo.
