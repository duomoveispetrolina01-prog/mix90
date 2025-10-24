# 🚀 Guia de Deployment - MIX App Digital

## 📋 Credenciais de Teste

### Usuário de Teste Principal
- **Email:** teste@mixapp.com
- **Senha:** 123456
- **Funciona em:** Qualquer domínio (incluindo mixapp.digital)

Este usuário possui:
- ✅ Perfil completo com fotos
- ✅ 2 matches ativos (Maria Silva e Ana Costa)
- ✅ Conversas com mensagens
- ✅ Todos os campos preenchidos
- ✅ Pronto para testar todas as funcionalidades

## 💾 Backup e Restauração do Banco de Dados

### Criar Backup

Para criar um backup completo do banco de dados:

```bash
npm run db:backup
```

Isso irá gerar um arquivo JSON em `backups/mixapp-backup-[timestamp].json` com todos os dados:
- Usuários e perfis
- Matches e mensagens
- Planos de assinatura
- Configurações do app
- Todas as tabelas do sistema

### Restaurar Backup

Para restaurar um backup:

```bash
npm run db:restore backups/mixapp-backup-[timestamp].json
```

## 🌐 Deploy na Vercel

### 1. Preparação

```bash
# Criar backup antes do deploy
npm run db:backup

# Instalar Vercel CLI
npm install -g vercel
```

### 2. Configurar Banco de Dados

A Vercel funciona melhor com **Neon PostgreSQL** (que já está sendo usado):

1. Acesse [Neon Console](https://console.neon.tech)
2. Crie um novo projeto (ou use o existente)
3. Copie a `DATABASE_URL`

### 3. Configurar Variáveis de Ambiente

No painel da Vercel, adicione:

```env
DATABASE_URL=postgresql://...
NODE_ENV=production
SESSION_SECRET=seu-secret-seguro-aqui
GOOGLE_CLIENT_ID=seu-google-client-id
GOOGLE_CLIENT_SECRET=seu-google-client-secret
```

### 4. Deploy

```bash
# Deploy para produção
vercel --prod

# Após o deploy, restaurar o backup
npm run db:restore backups/mixapp-backup-[timestamp].json
```

### 5. Configurar Domínio Customizado

No painel da Vercel:
1. Settings → Domains
2. Adicionar `mixapp.digital`
3. Configurar DNS conforme instruções

## 🌐 Deploy na Netlify

### 1. Preparação

```bash
# Criar backup
npm run db:backup

# Instalar Netlify CLI
npm install -g netlify-cli
```

### 2. Configurar Banco de Dados

A Netlify funciona com Neon PostgreSQL:

1. Use o mesmo banco Neon
2. Copie a `DATABASE_URL`

### 3. Configurar Build Settings

Criar arquivo `netlify.toml`:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "20"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### 4. Configurar Variáveis de Ambiente

No painel da Netlify, em Site Settings → Environment Variables:

```env
DATABASE_URL=postgresql://...
NODE_ENV=production
SESSION_SECRET=seu-secret-seguro-aqui
GOOGLE_CLIENT_ID=seu-google-client-id
GOOGLE_CLIENT_SECRET=seu-google-client-secret
```

### 5. Deploy

```bash
# Deploy para produção
netlify deploy --prod

# Restaurar backup
npm run db:restore backups/mixapp-backup-[timestamp].json
```

## 🔧 Scripts Disponíveis

```bash
# Desenvolvimento
npm run dev              # Iniciar servidor de desenvolvimento

# Build
npm run build            # Build para produção
npm run start            # Iniciar servidor de produção

# Banco de Dados
npm run db:push          # Sincronizar schema com banco
npm run db:push --force  # Forçar sincronização
npm run db:backup        # Criar backup completo
npm run db:restore       # Restaurar backup

# Utilities
npm run db:studio        # Abrir Drizzle Studio (visualizar dados)
```

## ⚙️ Configurações Importantes

### PostgreSQL (Neon)

O projeto usa Neon PostgreSQL que oferece:
- ✅ Serverless (perfeito para Vercel/Netlify)
- ✅ Escalabilidade automática
- ✅ Backups automáticos
- ✅ Conexões seguras
- ✅ Free tier generoso

### Session e Autenticação

- Sessions armazenadas em PostgreSQL
- Google OAuth configurado
- Login com email/senha funcionando
- Senhas com bcrypt (hash seguro)

### Features do Usuário Teste

O usuário `teste@mixapp.com` pode testar:

1. **Login/Autenticação** ✅
   - Login com email/senha
   - Google OAuth (se configurado)

2. **Perfil** ✅
   - Ver perfil completo
   - Editar informações
   - Upload de fotos

3. **Descoberta** ✅
   - Ver perfis disponíveis
   - Dar like/dislike
   - Super likes

4. **Matches** ✅
   - 2 matches criados
   - Ver lista de matches

5. **Chat** ✅
   - Conversas com Maria e Ana
   - Enviar mensagens
   - Receber mensagens

6. **Assinaturas** ✅
   - Ver planos disponíveis
   - Upgrade de conta

## 🔐 Segurança

### Senha do Usuário Teste

⚠️ **IMPORTANTE:** A senha `123456` é apenas para testes.

Para produção:
1. Altere a senha do usuário teste
2. Ou remova o usuário de teste
3. Use variáveis de ambiente para credenciais sensíveis

### Recomendações

- Use senhas fortes em produção
- Configure rate limiting
- Habilite HTTPS (automático em Vercel/Netlify)
- Configure CORS adequadamente
- Use variáveis de ambiente para secrets

## 📊 Monitoramento

Após o deploy, monitore:

- ✅ Logs de erro (Vercel/Netlify dashboard)
- ✅ Performance do banco (Neon dashboard)
- ✅ Uso de recursos
- ✅ Requisições por segundo

## 🆘 Troubleshooting

### Erro de Conexão com Banco

```bash
# Verificar DATABASE_URL
echo $DATABASE_URL

# Testar conexão
npm run db:push
```

### Erro no Build

```bash
# Limpar cache
rm -rf node_modules dist
npm install
npm run build
```

### Usuário Teste Não Funciona

```bash
# Restaurar backup
npm run db:restore backups/seu-backup.json

# Ou recriar usuário manualmente via Drizzle Studio
npm run db:studio
```

## 📞 Suporte

Para mais informações:
- [Documentação Vercel](https://vercel.com/docs)
- [Documentação Netlify](https://docs.netlify.com)
- [Documentação Neon](https://neon.tech/docs)

---

✅ **Tudo pronto para deploy em mixapp.digital!**
