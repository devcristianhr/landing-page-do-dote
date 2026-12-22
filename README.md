# Landing Page do DOTE

Página de apresentação do **DOTE** — app financeiro *Domine. Organize. Tenha. Equilibre.*

Versão direta, só o principal:

- Hero escuro premium (preto fosco + brasa): **"Seu dote, sob controle."**
- Celular grande com a tela real do app e botão **Baixar o beta** (`dote-beta.apk`, 1.1-beta, Android 10+)
- 4 funções em destaque: caixa real, contas e fixos, previsão de 30 dias e conquistas Faísca → Fogueira
- Diferencial: **não conecta banco nem Open Finance**; você registra na mão e seus dados são só seus
- Instruções curtas de instalação fora da loja

HTML/CSS puro em um único `index.html`, sem framework — página leve.

## Como publicar (GitHub Pages)

O workflow `.github/workflows/deploy-pages.yml` monta o site e publica no GitHub Pages
a cada push na branch `main`. Para ativar na primeira vez:

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **GitHub Actions**.
3. Faça um push (ou rode o workflow manualmente em **Actions → Publicar no GitHub Pages → Run workflow**).

A página fica em `https://devcristianhr.github.io/landing-page-do-dote/`
e o botão de download entrega o APK direto da página publicada.

## Por que `assets-src/*.b64`?

A imagem, as fontes e o APK são arquivos binários. Eles ficam guardados codificados em
base64 (texto) em `assets-src/` e o workflow de publicação decodifica tudo de volta para
`assets/` ao montar o site.

Nenhum segredo, chave ou dado pessoal neste repositório — a tela do app usa valores de exemplo.
