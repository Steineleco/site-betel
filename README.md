# BETEL — Troca de Óleo

Site institucional da **BETEL Troca de Óleo**: apresentação dos serviços automotivos, informações da loja e contato direto pelo WhatsApp para agendamento.

- **Produção:** https://site-betel-seven.vercel.app
- **Repositório:** https://github.com/Steineleco/site-betel

## Serviços apresentados

- Troca de óleo e filtros
- Fluido de freio e radiador
- Água desmineralizada e itens de manutenção preventiva

## Stack

- **HTML, CSS e JavaScript puro** (site estático, sem build)
- Estrutura: `index.html` (página principal), `assets/css/` (estilos), `assets/js/` (scripts) e `assets/img/` (logo, imagens e favicon)

## Como rodar localmente

Abra o `index.html` no navegador ou sirva a pasta:

```bash
git clone https://github.com/Steineleco/site-betel.git
cd site-betel
python -m http.server 8000
# abra http://localhost:8000
```

## Deploy

Publicado na **Vercel** com deploy automático a partir deste repositório. O domínio oficial do projeto é `site-betel-seven.vercel.app`.

## Contato da loja

- WhatsApp: (11) 94747-4044
- Instagram: @beteltrocadeoleo
- Endereço: Av. Engenheiro Armando Arruda Pereira, 2483 — Loja 3

## Autor

Desenvolvido por **Ricardo da Silva Santos** ([@Steineleco](https://github.com/Steineleco)).

## Segurança e melhorias

Validação e ajustes em 17/12/2026:

- Site estático, sem login, formulário, backend ou segredo no código; superfície de segurança mínima.
- Âncoras do menu (`#servicos`, `#sobre`, `#contato`) apontando para seções existentes.
- Favicon usando `assets/img/logo.png`, sem referência a arquivo ausente.
- Hero com título e chamada para WhatsApp.
- Links externos com `rel="noopener noreferrer"`.
- `og:image` absoluto, `og:url` e canonical para o domínio oficial.
- Headers de segurança em `vercel.json` (`X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` e `X-Frame-Options`).

Melhorias futuras / pendências:

- Confirmar com a loja telefone, endereço, preço da água desmineralizada e horário de funcionamento antes de alterar esse conteúdo.
- Substituir Tailwind/Font Awesome via CDN por arquivos locais ou adicionar SRI onde aplicável; Tailwind CDN não é recomendado em produção.
- Avaliar CSP compatível com os CDNs atuais.
- Comprimir `hero-betel.jpg` (cerca de 2,1 MB) e revisar imagens aparentemente não usadas (`agua.jpg`, `services.jpg`) antes de remover.
- Adicionar dados estruturados de negócio local após confirmar os dados da loja.
