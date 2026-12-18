# Protótipo · Gestão e Planeamento em Turismo (UA)

> ⚠️ **Protótipo académico.** Este site não é a página oficial da Universidade de Aveiro. Foi feito no âmbito de um trabalho de grupo e serve apenas para demonstração. Os formulários não enviam nem guardam dados.

🔗 **Ver o protótipo:** https://kr4zy2002.github.io/Website_GPT/

## Sobre o projeto

Protótipo clicável de uma landing page para divulgar a **Licenciatura em Gestão e Planeamento em Turismo** da Universidade de Aveiro, com uma área dedicada ao **Mestrado**. Foi desenvolvido para a unidade curricular **Marketing e Estratégias Digitais** (DEGEIT, Universidade de Aveiro, 2026/27), cujo projeto de semestre consiste em criar uma estratégia de comunicação digital para o curso.

O protótipo começou na tarefa A4 (website/landing page) e foi evoluindo ao longo das tarefas seguintes:

| Tarefa | O que acrescentou ao protótipo |
|---|---|
| **A4** · Website / landing page | Página da licenciatura pensada para a persona *Matilde*, a futura aluna: porquê a UA, plano de estudos, saídas profissionais, vida em Aveiro, como entrar, FAQ e contacto |
| **A5** · Email e mobile marketing | Fluxo da campanha de email: confirmação, guia de boas-vindas, preferências de email, cancelamento de subscrição e pré-visualização dos emails |
| **A6** · Social media | Ligação ao Instagram de demonstração [@degeitgpt](https://www.instagram.com/degeitgpt/) e medição de eventos (cliques, aberturas de FAQ, subscrições, etc.) |
| **A7** · Materiais digitais | Integração do vídeo «Um dia em Gestão e Planeamento em Turismo» |

## Conteúdo

- **Licenciatura:** página principal e subpáginas com o plano de estudos, as saídas profissionais, a vida em Aveiro e a candidatura (com simulador da nota de candidatura)
- **Mestrado:** apresentação, os três percursos, plano de estudos, saídas profissionais, candidatura e aviso de abertura de candidaturas
- **Campanha de email:** páginas de destino ligadas aos emails da campanha
- **Privacidade:** página «Como usamos os teus dados» e gestão de consentimento

## Aspetos técnicos

- HTML, CSS e JavaScript simples, sem frameworks nem build. Só as fontes são carregadas a partir do Google Fonts.

```
index.html      → estrutura e conteúdo de todas as páginas
style.css       → estilos
script.js       → navegação entre páginas, separadores, FAQ, modais, simulador de nota e eventos de medição
assets/         → logótipo, imagens de capa e vídeo do A7
```

- É responsivo e adapta-se a computador e telemóvel.
- Os eventos de medição estão marcados com atributos `data-ev` para demonstrar o plano de métricas, mas não são enviados para nenhum serviço de analytics.
- A página tem a etiqueta `noindex`, para não aparecer nos motores de busca.
- Está alojado no GitHub Pages, publicado a partir da branch `main`.

## Atualizar o site

1. Carrega os ficheiros alterados (`index.html`, `style.css`, `script.js` ou o que estiver em `assets/`) com **Add file → Upload files** e faz *Commit changes*. Os ficheiros com o mesmo nome são substituídos.
2. Espera 1–2 minutos até a tarefa *pages build and deployment* terminar no separador **Actions**.

## Autores

Grupo de Marketing e Estratégias Digitais, Universidade de Aveiro:

- **Hugo Afonso** (desenvolvimento do protótipo)
- **Rita Gil**
- **Juliana Rocha**

---

*Os dados sobre o curso (provas de ingresso, vagas, notas, parceiros) foram recolhidos de fontes públicas e podem não estar atualizados. Para informação oficial, consulta [ua.pt](https://www.ua.pt) e [dges.gov.pt](https://www.dges.gov.pt).*
