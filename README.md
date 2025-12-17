# Mundo Pet Shop

Projeto de site estático para o pet shop fictício **Mundo Pet**, com páginas de apresentação, serviços/produtos e formulário de contato. O objetivo é oferecer uma navegação simples para clientes conhecerem a loja, visualizar ofertas e encontrar canais de atendimento.

## Stack
- **HTML5** para estruturação das páginas (`index.html`, `sobre.html`, `loja.html`, `contatos.html`).
- **CSS3** com tipografia via Google Fonts (Roboto) em `styles/style.css`.
- **Assets estáticos** (imagens, vídeo MP4/WebM, ícones de redes sociais) em `assets/`.

## Arquitetura e organização
```
/ (raiz)
├─ assets/           # Imagens e vídeos usados nas páginas
├─ styles/style.css  # Folha de estilos global
├─ index.html        # Página inicial (banner, depoimentos, dicas, newsletter)
├─ sobre.html        # Institucional (história, vídeo, embed do Instagram)
├─ loja.html         # Serviços e produtos oferecidos
└─ contatos.html     # Formulário de contato e mapa incorporado
```

Cada página reutiliza o mesmo cabeçalho, menu e rodapé, mantendo consistência visual. Não há backend nem dependências externas além das fontes hospedadas pelo Google.

## Pré-requisitos
- Navegador moderno.
- Opcional: Python 3 instalado caso deseje subir um servidor HTTP local simples.

## Como rodar localmente (≤10 minutos)
1. Clone ou baixe este repositório.
2. Abra `index.html` diretamente no navegador **ou** sirva a pasta raiz com um servidor simples:
   ```bash
   cd WebSite-PetShop
   python -m http.server 8000
   ```
3. Acesse `http://localhost:8000` e navegue pelas páginas.

## Variáveis de ambiente
- O projeto não utiliza variáveis de ambiente.

## Testes e qualidade
- Não há suíte automatizada configurada. Como verificação manual, abra as páginas e confira se imagens, vídeo e embeds carregam corretamente.

## Deploy
Por ser estático, o site pode ser publicado em qualquer serviço de hospedagem de arquivos estáticos (ex.: GitHub Pages, Netlify ou servidor Apache/Nginx). Basta enviar o conteúdo da raiz, mantendo a mesma estrutura de pastas.
