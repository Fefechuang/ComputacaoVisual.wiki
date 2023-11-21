# Toon/Cel Shading

Toon shading, também conhecido como cel shading, é uma técnica de renderização gráfica usada em computação gráfica para dar aos gráficos uma aparência estilizada semelhante a desenhos animados ou quadrinhos. Em vez de reproduzir sombras e realismo detalhado, o toon shading simplifica as sombras em áreas distintas de cor sólida e destaca as arestas para criar uma aparência mais plana e visualmente simples. Ao aplicar toon shading, os objetos podem parecer ter menos detalhes e texturas realistas, mas ganham uma aparência mais expressiva e artística. Essa técnica é frequentemente utilizada para evocar um estilo visual específico ou para dar um toque único a projetos gráficos.

Aqui estão alguns passos básicos que geralmente são seguidos na implementação do toon shading:

1. Detecção de Bordas:

Uma etapa crucial no toon shading é a detecção de bordas. Isso envolve identificar as transições entre diferentes regiões de cor nos objetos 3D. Métodos como Sobel ou detecção de contornos podem ser usados para realçar essas bordas.

2. Sombreamento Plano:

Em vez de usar sombras suaves e contínuas, o toon shading aplica sombras planas. As áreas entre as bordas detectadas são preenchidas com cores sólidas, sem transições suaves de sombra.

3. Paleta de Cores Limitada:

O toon shading muitas vezes usa uma paleta de cores limitada, com cores sólidas e sem muitas variações tonais. Isso contribui para a estética cartunesca e simplificada.

4. Iluminação Simplificada:

A iluminação é frequentemente simplificada para destacar apenas áreas específicas. Em vez de simular uma iluminação realista com sombras suaves, o toon shading pode aplicar destaques e sombras de forma mais direta e estilizada.

5. Contornos Exagerados:

Os contornos dos objetos são muitas vezes exagerados para enfatizar a aparência de desenho animado. Isso pode ser alcançado usando linhas fortes ao longo das bordas detectadas.

6. Texturas Simples:

Texturas detalhadas são frequentemente evitadas em favor de áreas de cor sólida. Isso contribui para a simplificação geral da aparência.
A implementação exata pode variar dependendo do software, motor gráfico ou técnica específica utilizada. Toon shading é altamente flexível e pode ser ajustado para alcançar diferentes estilos visuais, desde algo mais próximo de um desenho animado até estilos mais sutis que apenas simplificam a representação visual.

# semelhanças e diferenças entre o toon/cel shading e o Gouraud e Phong shading