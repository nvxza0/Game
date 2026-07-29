# Game

Coleção de experiências interativas em arquivo único, sem build e sem dependências.

## Casa Interativa (`index.html`)

Interior completo de uma casa em 3D feito só com HTML, CSS e JavaScript — sem frameworks,
sem imagens e sem arquivos de áudio. Abra `index.html` no navegador.

### Ambientes

Corredor (o eixo que liga tudo), sala de estar, sala de jantar, cozinha, quarto principal,
quarto secundário, banheiro e escritório. Cada cômodo é um cenário de 1200×675 px com teto,
sanca, paredes laterais em perspectiva, rodapé, piso em `rotateX` real (madeira, porcelanato
ou mármore), janelas, portas e mobiliário desenhado em CSS.

### Navegação

- Clique em uma **porta** ou em um **arco** para abrir e entrar no ambiente vizinho.
- Clique nos cômodos da **planta baixa** (SVG) ou nos atalhos abaixo do palco.
- Teclado: `1`–`8` vão direto ao ambiente, `←`/`→` percorrem a casa, `L` alterna a luz,
  `N` alterna dia/noite, `Esc` fecha painéis.

### Interações

| Grupo | O que acontece |
| --- | --- |
| Iluminação | interruptor de parede por cômodo, botão de todas as luzes, modo dia/noite, lustre com dimmer de 3 níveis, abajures, pendentes, spots e fita de LED RGB |
| Portas e vãos | abertura com rotação 3D e rangido antes de trocar de ambiente |
| Aberturas | cortinas que correm, persiana que recolhe, céu com nuvens de dia e lua/estrelas de noite |
| Cozinha | cooktop com chamas, torneira com jato e respingo, geladeira que abre com luz interna, micro-ondas, gavetas |
| Banheiro | chuveiro com água e vapor que embaça o espelho, torneira, vaso com tampa e descarga |
| Sala e jantar | TV com imagem e estática, almofadas, velas, vitrola que gira e toca melodia |
| Quartos | cama que arruma/desarruma, guarda-roupa de duas portas, caixa de brinquedos, globo que gira, bola que quica |
| Escritório | dois monitores com código rolando, impressora que imprime, café com vapor, relógio de parede com a hora real |
| Progresso | contador de objetos descobertos (116 no total) e painel de inspeção com a descrição de cada peça |

Todos os efeitos sonoros são sintetizados ao vivo pela Web Audio API (osciladores e ruído
filtrado) e podem ser silenciados. Layout responsivo: no desktop a planta fica na coluna
lateral; até 1080 px ela vai para baixo do palco, que é redimensionado por JavaScript para
nunca sobrar borda.

## A pena desenha o Brasil (`pena-mapa-brasil.html`)

Animação em arquivo único: uma pena traça o contorno do mapa do Brasil.
