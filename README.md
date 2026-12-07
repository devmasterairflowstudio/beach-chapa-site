# CHAPA — site institucional (chapa.delivery)

Versão 2.0: site em HTML estático, publicado na Cloudflare (Worker só com arquivos estáticos).

## Estrutura

```
site/
  index.html          página inicial           → chapa.delivery/
  como-funciona.html  como funciona            → /como-funciona
  praias.html         praias atendidas         → /praias
  vendedores.html     para vendedores          → /vendedores
  faq.html            ajuda e dúvidas          → /faq
  seguranca.html      segurança                → /seguranca
  sobre.html          sobre                    → /sobre
  termos.html         termos de uso            → /termos
  privacidade.html    privacidade              → /privacidade
  404.html            página não encontrada
  robots.txt, sitemap.xml, favicon.svg, favicon-32.png, apple-touch-icon.png, icon.png
wrangler.toml         configuração da Cloudflare
.github/workflows/deploy.yml   publica a cada push na branch de deploy
```

Cada página é autossuficiente (estilos no próprio arquivo, fontes do Google Fonts, Google Tag Manager GTM-PD7L2W6Z).

## Publicar

Todo push na branch `claude/wizardly-darwin-7aGau` (ou `main`) publica sozinho pelo GitHub Actions.
Para editar uma página: altere o arquivo em `site/` e envie.

Teste local (opcional): `npx wrangler@4.96.0 dev` e abra http://localhost:8787

## Voltar para a versão anterior

- Código da v1 (Next.js): branch `claude/backup-site-v1-2026-12-07` (commit d30d16e).
- Site no ar: Cloudflare → Workers & Pages → chapa-delivery → Deployments → Rollback.
