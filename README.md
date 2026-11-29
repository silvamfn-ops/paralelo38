# Paralelo 38 · Açores 2026 (App PWA)

Aplicação web progressiva (PWA) otimizada para **Android / Telemóvel** e alojamento gratuito no **GitHub Pages**, concebida para a expedição de 5 dias à **Ilha de São Miguel (30 de Novembro a 4 de Dezembro de 2026)**.

## Funcionalidades Incluídas
- **Roteiro & Horários (Dia 1 a Dia 5):** Datas ajustadas a partir de 30 de Novembro de 2026, cronograma completo, distância/duração, dicas históricas, notas de grupo (Cozido das Furnas, marés da Ferraria, pôr do sol nos Mosteiros) e marcação de etapas concluídas.
- **Navegação GPS Dupla (Waze & Google Maps):** Todos os pontos de interesse possuem botões diretos para abrir navegação curva-a-curva no **Waze** (`waze.com/ul`) ou no **Google Maps**, além de percursos GPX/KMZ reais desenhados no mapa interativo.
- **Alojamento Configurável (Quinta da Paz):** Pré-configurado com **Quinta da Paz** (São Miguel), com acesso direto à navegação para o alojamento em qualquer momento e separador **Definições** para editar o nome, morada exata e coordenadas GPS (`Lat, Lng`).
- **Meteorologia & Alertas:** Previsão detalhada para os 5 dias da viagem em São Miguel, atualização em tempo real (Open-Meteo) quando online, funcionamento 100% offline e alertas práticos cruzados com o roteiro.
- **Caderno de Bordo & Checklist (Grupo 9 Pessoas):** Checklist do organizador/viajante, contactos de emergência e restaurantes, controlo de reservas e divisor de despesas para 9 participantes.

## Como instalar no GitHub Pages
1. Crie um repositório no GitHub (ex.: `paralelo38-acores-2026`).
2. Carregue todos os ficheiros deste ZIP (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`) para a raiz (`main`) do repositório.
3. Aceda a **Settings → Pages → Build and deployment**, escolha **Deploy from a branch** (`main` / `/ (root)`) e guarde.
4. Abra o link gerado no Google Chrome do Android e toque em **"Adicionar ao ecrã principal"** para instalar como App nativa com suporte offline.
