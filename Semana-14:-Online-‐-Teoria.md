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

![image](https://github.com/Fefechuang/ComputacaoVisual/assets/74374381/33f35ec7-57b1-4419-98b4-4cb2ecdeeb2e)

Imagem renderizada usando toon/cel shading

# Toon/Cel Shading e o Gouraud e Phong Shading

Toon/cel shading, Gouraud shading e Phong shading são técnicas de renderização gráfica que buscam atingir diferentes estilos visuais e níveis de realismo. Aqui estão as semelhanças e diferenças entre eles:

## Semelhanças:

1. Objetivo de Representação Gráfica:

Todos esses métodos são utilizados para representar graficamente objetos tridimensionais em um ambiente 3D.

2. Iluminação:

Toon shading, Gouraud shading e Phong shading envolvem a simulação de iluminação em objetos 3D.

## Diferenças:

1. Estilo Visual:

Toon/Cel Shading: Busca um estilo visual estilizado e simplificado, muitas vezes sem preocupação com detalhes realistas. Foca em cores sólidas, bordas definidas e sombras planas, assemelhando-se a desenhos animados ou quadrinhos.
Gouraud Shading: Oferece uma representação mais suave das variações de iluminação, resultando em sombras mais suaves e transições de cor nos objetos. Pode parecer mais realista em comparação com toon shading.
Phong Shading: Similar ao Gouraud shading, mas com um cálculo mais preciso da iluminação nas superfícies, o que resulta em áreas de destaque mais concentradas e sombras mais suaves. Tende a proporcionar uma aparência mais realista do que Gouraud shading.

2. Cálculo de Iluminação:

Toon/Cel Shading: Usa técnicas de sombreamento plano e limita a quantidade de detalhes na iluminação para criar uma estética mais simples.
Gouraud Shading: Calcula a intensidade de cor em vértices e interpola esses valores ao longo das faces para criar transições de cor suaves.
Phong Shading: Calcula a iluminação para cada pixel individualmente, permitindo uma representação mais precisa de reflexos e realces.

3. Ênfase nas Bordas:

Toon/Cel Shading: Enfatiza as bordas dos objetos para criar uma aparência de desenho animado ou quadrinho.
Gouraud e Phong Shading: Não têm ênfase especial nas bordas. A representação é mais suave e realista.

4. Complexidade Computacional:

Toon/Cel Shading: Menos complexo computacionalmente, pois simplifica muitos aspectos da representação visual.
Gouraud e Phong Shading: Mais complexos, pois envolvem cálculos mais detalhados para simular iluminação realista.
Em resumo, enquanto o toon/cel shading busca um estilo visual estilizado e simplificado, Gouraud e Phong shading visam uma representação mais realista, com Phong shading sendo mais preciso e, portanto, mais intensivo computacionalmente. A escolha entre essas técnicas depende do estilo desejado e dos recursos disponíveis.

![image](https://github.com/Fefechuang/ComputacaoVisual/assets/74374381/7dc59f59-d4c6-456d-80e6-5a57d6139a93)

### Referencias 

ChatGPT e Google Images 