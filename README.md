# Mini Bio – Site Estático (S3)

Site estático simples (HTML/CSS) para publicação no **Amazon S3**.

## 📦 Estrutura do Projeto

```
mini-bio/
├── index.html
├── profile.jpg   # sua foto (substitua)
└── cv.pdf        # opcional
```

> Dica: renomeie sua foto para **profile.jpg** ou ajuste a referência no `index.html`.

---

## ⬇️ Como baixar

**Opção A: ZIP**
1. Baixe o arquivo `.zip` do projeto.
2. Extraia o conteúdo para uma pasta local (ex.: `mini-bio/`).

**Opção B: Git**
```bash
git clone https://github.com/<seu-usuario>/<seu-repo>.git
cd <seu-repo>
```

---

## ☁️ Publicando no S3 como Site Estático

### 1) Criar o bucket (Console AWS)
1. Vá para **Amazon S3** → **Create bucket**.
2. Escolha um nome único (ex.: `minibio-seu-nome`).
3. Selecione a região.
4. Em *Block Public Access*, desmarque para site público simples (ou mantenha bloqueado se usar CloudFront + OAC).
5. Clique em **Create bucket**.

### 2) Upload dos arquivos
1. Abra o bucket → **Upload** → adicione `index.html`, `profile.jpg` (e outros).  
2. Clique em **Upload**.

### 3) Habilitar Static Website Hosting
1. No bucket, vá em **Properties**.
2. Em *Static website hosting*, habilite e defina:  
   - **Index document**: `index.html`  
   - **Error document**: `index.html` (ou outro).  
3. Salve.

### 4) Permissão pública de leitura (GetObject)
No bucket → **Permissions → Bucket Policy** → cole a seguinte policy (troque `SEU-BUCKET` pelo nome real):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowGetObjectPublicRead",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::SEU-BUCKET/*"
  }]
}
```

### 5) Testar o site
Acesse a URL em **Properties → Static website hosting**, por exemplo:

```
http://SEU-BUCKET.s3-website-REGIAO.amazonaws.com
```

---

## 🔐 Alternativa segura (produção)
- Mantenha o bucket **privado**.  
- Crie uma distribuição **CloudFront + OAC**.  
- O CloudFront gerará a política de acesso ao bucket automaticamente.  
- Benefícios: HTTPS, cache global, logs e controle de acesso.

---

## 🚀 Troubleshooting
- **403 Forbidden** → Permissões incorretas (veja *Block Public Access* e *Bucket Policy*).  
- **404 Not Found** → Verifique se `index.html` está no raiz.  
- **Arquivos não abrem** → Confirme o *Content-Type* ao subir (HTML, imagens, etc.).  
