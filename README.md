# Game

## Mapa 3D de Terreno (`index.html`)

Mapa 3D de terreno procedural em um único arquivo HTML, sem build e sem dependências locais
(Three.js carregado por CDN via `importmap`). Basta abrir `index.html` no navegador.

### Recursos

- **Relevo procedural** com ruído de Perlin próprio (fBm), determinístico por semente.
- **4 tipos de relevo**: Ilha (máscara radial), Montanhas (ruído *ridged*), Colinas e Platôs/Canyon (terraceado).
- **Coloração por altitude e inclinação**: água, praia, campo, floresta, rocha e neve; encostas íngremes viram rocha.
- **Água animada** com nível ajustável, que redefine praia, vegetação e curvas de nível.
- **Vegetação instanciada** (`InstancedMesh`) posicionada só em cotas e declives compatíveis.
- **Ciclo de luz** (5h–21h) com cor do sol, céu em gradiente, neblina e sombras dinâmicas.
- **Curvas de nível** geradas por *marching squares* sobre a grade de alturas.
- **Leitura de cota** sob o cursor via raycast, resolução da malha de 48 a 384 segmentos,
  vista de topo, rotação automática e exportação da vista em PNG.

### Controles

| Ação | Comando |
| --- | --- |
| Orbitar | arrastar com o botão esquerdo |
| Zoom | scroll |
| Deslocar (pan) | arrastar com o botão direito |
| Ler altitude | mover o mouse sobre o terreno |

Todos os parâmetros ficam no painel lateral esquerdo. "Novo mapa" sorteia uma semente nova.
