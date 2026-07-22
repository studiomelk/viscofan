# 🎯 VISCOFAN — Regras de Ouro

**Quiz de segurança + Pesquisa de clima com Supabase**

## 🚀 Deploy no Netlify (Recomendado)

1. **Acesse:** https://app.netlify.com
2. **Clique:** "Add new site" → "Deploy manually"  
3. **Arraste os arquivos:** `index.html`, `config.js`, `.gitignore`
4. **Pronto!** App estará online em minutos

## ⚙️ Configuração

### Criar `config.js`
Crie um arquivo `config.js` com suas credenciais Supabase:

```javascript
const CONFIG = {
  SUPABASE_URL: "https://seu-projeto.supabase.co",
  SUPABASE_ANON: "sb_public_sua_chave_aqui",
  MIN_RESPONDENTES: 5
};
```

**Onde encontrar?**
- URL: Supabase Settings → General → Project URL
- Chave: Supabase Settings → API Keys → Publishable key

### Criar usuário admin
No Supabase SQL Editor, execute:
```sql
INSERT INTO auth.users (id, email, encrypted_password, email_confirmed_at, created_at, updated_at, aud, role)
VALUES (
  gen_random_uuid(),
  'seu_email@empresa.com',
  crypt('sua_senha_forte', gen_salt('bf')),
  now(),
  now(),
  now(),
  'authenticated',
  'authenticated'
);
```

## 📊 Como usar

**Funcionários:**
- Acessam link público
- Respondem quiz + pesquisa
- Acesso anônimo (sem login)

**Você (admin):**
- Mesmo link do app
- Clica "Área administrativa"
- Faz login com seu email/senha
- Vê todas as respostas
- Exporta relatório em .doc
- Sorteia vencedor

## 🔒 Segurança

✅ Dados sensíveis protegidos no Supabase (RLS ativa)
✅ `config.js` não é versionado (não fica no Git)
✅ Painel admin protegido por login
✅ Funcionários só conseguem inserir dados
✅ Você controla quem vê as respostas

## 📁 Arquivos

- `index.html` — Aplicativo completo
- `config.js.example` — Template de configuração
- `supabase_setup.sql` — Schema do banco (referência)
- `.gitignore` — Exclui config.js do Git

---

**Pronto?** Deploy no Netlify e compartilhe o link com seus funcionários!
