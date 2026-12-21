# Perfil — Privacy

Página de perfil estática (HTML + CSS + JS, sem framework), com:

- layout de perfil (capa, avatar, bio, stats, oferta de assinatura, planos, posts bloqueados)
- checkout Pix com QR Code e copia e cola (BR Code EMV gerado no navegador)
- bloqueio de bots/crawlers (TikTok/ByteDance, Meta/Instagram, Google, AI bots, headless)

## Rodar

```sh
npm i
npm run dev
```

## Build

```sh
npm run build
```

Saída em `dist/`.

## Configuração

Tudo fica no objeto `CONFIG` dentro de `index.html`: nome, handle, bio, imagens, stats, textos da oferta, planos, posts e dados do Pix.
