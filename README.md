# Celso Varela — Portfólio

Portfólio pessoal de **Celso Varela**, Full Stack Developer em Java, Spring Boot e Angular (Praia, Cabo Verde).

Página única em HTML, CSS e JavaScript, sem dependências nem passo de build.

## Conteúdo

| Ficheiro | Descrição |
|---|---|
| `index.html` | Portfólio atual: design claro com gradientes, modo escuro, projetos com galeria de ecrãs |
| `foto.jpg` | Fotografia de perfil |
| `capturas/` | Capturas reais dos projetos (WebP) |
| `thumb.png` | Imagem de pré-visualização para partilha (Open Graph) |
| `versao-laranja.html`, `thumb-laranja.png` | Versão anterior do design, guardada como referência |

## Ver localmente

Abra `index.html` no browser, ou sirva a pasta:

```bash
python -m http.server 8000
```

e vá a `http://localhost:8000`.

## Publicar

Funciona em qualquer alojamento estático (GitHub Pages, Netlify, Vercel). Depois de publicar, troque `og:image` em `index.html` pelo endereço completo de `thumb.png` para a imagem aparecer ao partilhar o link.
