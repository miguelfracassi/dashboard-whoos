# Painel Glass (Vercel + Neon)
1. Neon (neon.tech) → crie o projeto e copie a "Connection string" (postgresql://...). A tabela "painel" é criada sozinha no primeiro acesso.
2. Vercel → Settings → Environment Variables:
   GROQ_API_KEY, DATABASE_URL (connection string do Neon), API_KEY (a key do seu bot, invente uma longa)
3. Faça o deploy da pasta (a raiz do projeto é esta pasta). Faça Redeploy depois de criar as variáveis.
Páginas: / · /gerenciar/products · /gerenciar/tickets · /vendas · /developers/api

Novidades: categorias de produtos (crie em /gerenciar/products) e estoque infinito (marque "Estoque infinito" no produto). Nao precisa alterar o banco.
Se a IA der erro de modelo, crie GROQ_MODEL na Vercel (ex.: openai/gpt-oss-120b, sem ponto no final).

Cupons: cadastre em /gerenciar/coupons. O bot chama POST /api/quote (resumo com desconto) e depois POST /api/tickets com productId e coupon.

Embeds: crie DISCORD_TOKEN (token do bot) e, opcionalmente, DISCORD_GUILD_ID na Vercel. O bot precisa de Ver canal e Enviar mensagens nos canais. Pagina: /gerenciar/embeds

Comandos personalizados: /gerenciar/commands. Variaveis: DISCORD_TOKEN, DISCORD_PUBLIC_KEY, DISCORD_GUILD_ID. No Discord Developer Portal, em Interactions Endpoint URL, coloque https://SEU-SITE/api/discord
