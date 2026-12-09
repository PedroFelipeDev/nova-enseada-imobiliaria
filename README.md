# Nova Enseada Imóveis

Site institucional responsivo, em português do Brasil, com apresentação do futuro lançamento Villa Palmeiras, da Construtora Horizonte e contato pelo WhatsApp. Projeto demonstrativo: marca, contatos, empreendimento e valores são fictícios.

## Estrutura

- `index.html`: página, estilos e interações.
- `assets/`: fontes, foto do imóvel (`casa-piscina.webp`, CC0, [rawpixel](https://www.rawpixel.com/image/5907779/photo-image-public-domain-free-cc0)), favicon e bibliotecas locais GSAP, ScrollTrigger e Lenis.
- SVGs na raiz: identidades visuais da imobiliária e de Falcão Dev.
- `vercel.json`: configuração de hospedagem estática, sem instalação ou build.

## Executar localmente

Abra `index.html` no navegador ou, com Python instalado, execute na raiz:

```sh
python -m http.server 8000
```

Acesse http://localhost:8000.

## Publicar na Vercel

1. Em **Add New → Project**, importe `PedroFelipeDev/nova-enseada-imobiliaria`.
2. Use a branch `main` e a raiz do repositório como **Root Directory**.
3. A configuração versionada usa **Framework Preset: Other**, sem comandos de instalação/build e **Output Directory: .**.
4. Clique em **Deploy**. Não são necessárias variáveis de ambiente.

Após conectar o repositório, novos commits na branch de produção acionam novos deploys.

Documentação: https://vercel.com/docs/builds/configure-a-build

## Manutenção

Conteúdo, links de WhatsApp e condições dos imóveis ficam em `index.html`. Atualize valores e disponibilidade antes de divulgar campanhas. Preserve as licenças de terceiros incluídas em `assets/`.

## Licença e marcas

O código deste projeto é distribuído sob a licença MIT (veja `LICENSE`). A licença **não** cobre as marcas e identidades visuais: o logotipo e o nome da Falcão Dev (`ofalcaodev.svg`) e a marca fictícia Nova Enseada Imóveis (`logo-nova-enseada.svg`) não podem ser reutilizados como identidade própria sem autorização. Bibliotecas e imagem de terceiros mantêm suas licenças originais.

Desenvolvido por [Falcão Dev](https://ofalcaodev.com.br).
