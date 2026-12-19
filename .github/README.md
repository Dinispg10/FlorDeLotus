# Flor de Lotus

Agenda de marcações para um salão de beleza. Corre como programa de computador (Windows) e no telemóvel, como página web instalável, com os mesmos dados nos dois.

## O que faz

- Agenda por dia e por semana, com uma cor por funcionária e sem deixar sobrepor marcações.
- Visitas com vários serviços seguidos e marcações que se repetem de X em X semanas.
- Ficha e histórico de cada cliente, incluindo faltas.
- Lembretes por WhatsApp com o texto já preenchido.
- Estatísticas por dia, semana e mês, visíveis só para a gerente.
- Folgas, férias, feriados e horários especiais.
- Sem internet, mostra a última agenda guardada no aparelho.

## Tecnologias

React, TypeScript e Vite; Tauri para o programa de computador; Supabase para a base de dados, contas e atualização em tempo real.

## Correr no computador

Precisas de Node.js 20 ou mais recente. Para a versão de computador, também do Rust e das [dependências do Tauri](https://tauri.app/start/prerequisites/).

1. Cria um projeto no Supabase e corre `supabase/schema.sql` no SQL Editor.
2. Cria um ficheiro `.env` na raiz:

   ```
   VITE_SUPABASE_URL=https://o-teu-projeto.supabase.co
   VITE_SUPABASE_ANON_KEY=a-tua-chave-anon
   ```

3. Instala e arranca:

   ```bash
   npm install
   npm run dev          # no navegador
   npm run tauri dev    # programa de computador
   ```

## Organização

| Pasta | Conteúdo |
|---|---|
| `src/components` | Ecrãs e janelas |
| `src/lib` | Acesso aos dados, datas, agenda e estatísticas |
| `src-tauri` | Programa de computador |
| `supabase` | Estrutura da base de dados e migrações |
| `.github/workflows` | Publicação de versões e cópias de segurança |
