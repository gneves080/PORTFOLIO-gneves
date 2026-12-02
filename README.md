# Portfólio — Gabriel Neves dos Santos

Site de portfólio profissional de **Gabriel Neves dos Santos**, desenvolvedor Full Stack com foco em **Java** e **Spring Boot**, formado em Administração e em formação em Tecnologia da Informação na EBAC.

O projeto reúne apresentação profissional, habilidades técnicas, projetos, formação e canais de contato em uma página única, responsiva e leve, construída sem frameworks nem etapa de build.

## Destaques

- **Design tecnológico e minimalista:** tema escuro com detalhes em azul e ciano, malha de fundo e uma rede de pontos animada em canvas.
- **Totalmente responsivo:** layout adaptado para desktop, tablet e smartphone.
- **Projetos configuráveis:** cada projeto tem status (*Em desenvolvimento*, *Concluído* ou *Publicado*) e links opcionais de demonstração e código-fonte.
- **Jogo da Cobrinha jogável:** a demonstração roda direto na página, com teclado ou botões na tela.
- **Contato direto:** botões para WhatsApp (com mensagem pré-preenchida) e e-mail.
- **Acessibilidade e desempenho:** foco visível, `aria-label` nos elementos interativos, suporte a `prefers-reduced-motion` e animação de fundo que pausa quando a aba fica em segundo plano.

## Seções

| Seção | Conteúdo |
|---|---|
| Início | Apresentação, cargo, chamada para projetos e contato |
| Sobre mim | Trajetória, formação e principais competências |
| Habilidades técnicas | Back-end, Front-end, banco de dados, ferramentas e qualidade |
| Projetos | API de Streaming de Música e Jogo da Cobrinha |
| Diferenciais | Visão administrativa, Full Stack, código sustentável e resolução de problemas |
| Formação | Linha do tempo acadêmica |
| Contato | WhatsApp, e-mail e GitHub |

## Projetos em destaque

### API de Streaming de Música
API REST em Java e Spring Boot com catálogo de artistas, álbuns e faixas, playlists, planos de assinatura (FREE e PREMIUM), histórico de reprodução e autenticação JWT.
Repositório: [github.com/gneves080/api-musica](https://github.com/gneves080/api-musica)

### Jogo da Cobrinha
Versão do clássico jogo em JavaScript e HTML5 Canvas, jogável diretamente no portfólio.

## Tecnologias

- HTML5, CSS3 e JavaScript (sem dependências)
- Canvas API para o fundo animado e para o jogo
- Google Fonts (Bricolage Grotesque e Source Sans 3)

## Estrutura do repositório

```
.
├── index.html   # página completa (HTML, CSS e JavaScript)
└── README.md
```

## Executar localmente

Não há instalação nem build. Basta abrir o arquivo no navegador:

```bash
git clone https://github.com/gneves080/<nome-do-repositorio>.git
cd <nome-do-repositorio>
# abra o index.html no navegador, ou sirva a pasta:
npx serve .
```

## Personalização

Os dados editáveis ficam no topo do `<script>` do `index.html`.

**Contato e redes**

```js
const CONFIG = {
  email: "seu@email.com",
  whatsapp: "5524999999999",       // DDI 55 + DDD + número, só dígitos
  phone: "(24) 99999-9999",        // como aparece na página
  github: "https://github.com/seu-usuario",
  linkedin: ""                     // preencha para exibir o LinkedIn
};
```

**Projetos**

Cada item do array `PROJECTS` aceita:

| Campo | Descrição |
|---|---|
| `nome` | Nome do projeto |
| `status` | `"desenvolvimento"`, `"concluido"` ou `"publicado"` |
| `problema` | Problema que o projeto resolve |
| `funcs` | Lista de funcionalidades |
| `tech` | Tecnologias utilizadas |
| `destaque` | Destaque técnico da implementação |
| `demo` | Link de demonstração (`"#jogo"` abre o jogo da cobrinha) |
| `code` | Link do código-fonte; use `null` para ocultar o botão |
| `img` | Captura de tela como *data URI* (opcional) |

Botões sem link ficam desativados, o que evita apresentar projetos como publicados antes da hora.

## Deploy na Vercel

1. Envie o `index.html` e o `README.md` para a raiz de um repositório no GitHub.
2. Na Vercel, clique em **Add New → Project** e importe o repositório.
3. Em **Framework Preset**, escolha **Other**. Deixe *Build Command* e *Output Directory* em branco.
4. Clique em **Deploy**.

Cada novo `git push` na branch principal publica uma nova versão automaticamente.

## Contato

- WhatsApp: (24) 98845-1644
- E-mail: gneves080@gmail.com
- GitHub: [github.com/gneves080](https://github.com/gneves080)

---

Desenvolvido por Gabriel Neves dos Santos.
