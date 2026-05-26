# 🐾 Bicho & Cia — Clínica Veterinária

Site institucional da **Bicho & Cia Clínica Veterinária**, localizada em Barra Mansa, RJ.

## 🌐 Demo

Acesse via GitHub Pages após configurar (veja abaixo).

## ✨ Funcionalidades

- Layout responsivo (mobile-first)
- Navegação com scroll suave e destaque de seção ativa
- Seção de serviços com cards animados
- Seção "Sobre" com valores da clínica
- Resumo de avaliações do Google (estático)
- Formulário de contato com feedback visual
- Animações com Intersection Observer (sem dependências)
- Botão "voltar ao topo"
- SEO básico com meta tags

## 🗂️ Estrutura

```
bicho-e-cia/
├── index.html      # Página principal
├── style.css       # Estilos (CSS puro, variáveis)
├── main.js         # Scripts (Vanilla JS)
└── README.md       # Este arquivo
```

## 🚀 Deploy no GitHub Pages

1. Crie um repositório no GitHub (ex: `bicho-e-cia`)
2. Faça upload dos arquivos (`index.html`, `style.css`, `main.js`)
3. Vá em **Settings → Pages**
4. Em **Source**, selecione `Deploy from a branch`
5. Escolha a branch `main` e a pasta `/ (root)`
6. Clique em **Save** — em alguns minutos o site estará disponível em:
   `https://SEU_USUARIO.github.io/bicho-e-cia/`

## 📬 Formulário de Contato

O formulário atualmente simula o envio. Para receber as mensagens de verdade, integre com:
- **[Formspree](https://formspree.io/)** — gratuito, só trocar o `action` do form
- **[Web3Forms](https://web3forms.com/)** — alternativa gratuita
- Ou seu próprio backend

### Exemplo com Formspree:
```html
<form action="https://formspree.io/f/SEU_ID" method="POST">
```

## 🎨 Cores & Tipografia

| Variável          | Valor     | Uso                  |
|-------------------|-----------|----------------------|
| `--verde`         | `#2d5a27` | Cor principal        |
| `--verde-claro`   | `#5a9e50` | Destaques            |
| `--terracota`     | `#c4622d` | Acentos / itálicos   |
| `--creme`         | `#faf7f2` | Background           |
| `--marrom`        | `#5c3d1e` | Footer               |

**Fontes:** Playfair Display (títulos) + DM Sans (corpo) via Google Fonts

## 📋 Personalização

- **Telefone:** Adicione o número no HTML nos blocos de contato
- **Fotos reais:** Substitua os emojis por imagens da clínica em `.hero-card` e `.sobre-card-main`
- **Google Maps:** Troque o link `https://maps.google.com/?q=...` pelo link real do Google Maps da clínica
- **Avaliações:** Atualize as reviews e porcentagens conforme necessário

## 📄 Licença

Projeto criado para uso da Bicho & Cia Clínica Veterinária.
