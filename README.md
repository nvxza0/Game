# Game

Coleção de experiências interativas em arquivo único, sem build e sem dependências locais.

## Casa 3D em Three.js (`index.html`)

Interior completo de uma casa em 3D: sala de estar, cozinha, quarto, banheiro e corredor,
com paredes, portas, janelas, piso, teto, iluminação interna, sombras e texturas.
Tudo em **um único arquivo**, com o Three.js importado por CDN (`unpkg`, via import map).
Abra `index.html` no navegador — não há instalação nem servidor obrigatório.

### Planta (16 × 12 m, pé-direito 2,8 m)

```
            z = -6  (fachada sul: 3 janelas)
  ┌───────────────────────────────┬───────────────────────────┐
  │  SALA DE ESTAR                │  COZINHA                  │
  │  x -8..0.5 · z -6..-1         │  x 0.5..8 · z -6..-1      │
  ├───────────────────────────────┴───────────────────────────┤
  │  CORREDOR  z -1..1   (porta de entrada na parede oeste)   │
  ├───────────────────────────────┬───────────────────────────┤
  │  QUARTO                       │  BANHEIRO                 │
  │  x -8..1 · z 1..6             │  x 1..8 · z 1..6          │
  └───────────────────────────────┴───────────────────────────┘
            z = +6  (fundo: 2 janelas)
```

### Conteúdo da cena

| Ambiente | Móveis e elementos |
| --- | --- |
| Sala de estar | sofá de 3 lugares, poltrona, mesa de centro com decoração, TV com imagem e soundbar, rack, estante com livros, luminária de pé, planta, tapete, quadros, parede de destaque |
| Cozinha | bancada corrida com armários e gavetas, tampo de mármore, cuba, torneira, fogão com forno e 4 bocas, coifa, armários aéreos, faixa de azulejos, geladeira, mesa redonda com 4 cadeiras, pendentes |
| Quarto | cama com cabeceira, colchão, edredom e travesseiros, guarda-roupa de 3 portas, dois criados-mudos com abajures, banqueta, tapete, quadro, parede de destaque |
| Banheiro | gabinete com cuba de apoio e torneira, espelho com arandelas, vaso sanitário com caixa acoplada, box com base, vidros e chuveiro, azulejos, toalheiro com toalhas, cesto |
| Corredor | porta de entrada, portas que abrem sozinhas ao aproximar, aparador, espelho, tapete de passadeira, plantas, plafons |
| Exterior | céu dia/noite, terreno, calçada, árvores e arbustos vistos pelas janelas |

### Controles

- **Andar:** `W` `A` `S` `D` ou setas · **Correr:** `Shift` · **Olhar:** mouse (clique para travar o cursor)
- **Celular:** joystick à esquerda para andar, arrastar do lado direito para olhar
- `L` liga/desliga as luzes · `N` alterna dia/noite · `O` alterna 1ª pessoa/órbita · `C` mostra/oculta o teto
- Botões de navegação rápida levam direto a cada cômodo

A câmera fica presa a 1,65 m do chão e colide com paredes e móveis (lista de retângulos AABB),
então não atravessa o piso nem sai da área da casa. No modo órbita os limites de distância e
de ângulo são recalculados a cada quadro para a câmera permanecer dentro do cômodo.

### Como modificar

- **Dimensões dos cômodos:** `CONFIG.house` (largura, profundidade, pé-direito, espessura) e
  `CONFIG.layout` (linhas de divisão). Depois ajuste os retângulos em `ROOMS`.
- **Novos móveis:** escreva uma função `criarX()` que devolve um `THREE.Group` "olhando para +Z",
  adicione em `gFurniture` e registre a colisão com `addBoxCollider(x, z, largura, profundidade)`.
- **Cores e materiais:** `CONFIG.colors`, as funções de textura (`drawWood`, `drawTiles`, …) e o
  catálogo `MAT`.
- **Iluminação:** `ambient`, `hemi`, `sun` e as constantes `DAY` / `NIGHT`; luminárias em
  `criarPlafon`, `criarPendente`, `criarAbajur` e `criarLuminariaPe`.

## Casa interativa em CSS (`casa-css.html`)

Versão anterior do projeto: interior de uma casa feito apenas com HTML, CSS e JavaScript
(sem Three.js e sem WebGL), com 8 ambientes em perspectiva CSS, planta baixa em SVG,
116 objetos interativos e efeitos sonoros sintetizados pela Web Audio API.

## A pena desenha o Brasil (`pena-mapa-brasil.html`)

Animação em arquivo único: uma pena traça o contorno do mapa do Brasil.
