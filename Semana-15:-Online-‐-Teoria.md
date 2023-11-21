# Diferença entre mul(tex1, tex2) e tex1 * tex2

A diferença entre os dois códigos está na linha return mul(tex1, tex2);. No primeiro código, a função mul() é usada para multiplicar as cores das duas texturas. No segundo código, a multiplicação é realizada diretamente entre as variáveis tex1 e tex2.

A diferença entre esses dois métodos de multiplicação é que a função mul() usa uma operação de multiplicação de matrizes. Essa operação multiplica as matrizes de cor das duas texturas, resultando em uma nova matriz de cor.

A multiplicação direta entre as variáveis tex1 e tex2 resulta em uma multiplicação de cada componente de cor das duas texturas. Isso significa que os valores de cada componente de cor são multiplicados entre si.

Aqui está um exemplo de como os dois métodos de multiplicação se comportam:

tex1 = (1.0, 0.0, 0.0, 1.0), tex2 = (0.0, 1.0, 0.0, 1.0)

mul(tex1, tex2) = (0.0, 0.0, 0.0, 1.0)

tex1 * tex2 = (0.0, 0.0, 0.0, 1.0)

Como você pode ver, os dois resultados são iguais. Isso ocorre porque as duas texturas têm valores iguais para todos os componentes de cor.

No entanto, se as texturas tiverem valores diferentes para os componentes de cor, os dois métodos de multiplicação produzirão resultados diferentes.

Por exemplo, considere as seguintes texturas:

tex1 = (1.0, 0.5, 0.0, 1.0), tex2 = (0.0, 1.0, 0.5, 1.0)

mul(tex1, tex2) = (0.5, 0.25, 0.25, 1.0)

tex1 * tex2 = (0.0, 0.25, 0.25, 1.0)

Como você pode ver, os dois resultados são diferentes. Isso ocorre porque a função mul() multiplica as matrizes de cor das duas texturas, resultando em uma nova matriz de cor com componentes de cor diferentes.

Portanto, a diferença entre os dois códigos que você forneceu é que eles usam métodos diferentes de multiplicação das cores das duas texturas. A função mul() produz resultados mais precisos, pois multiplica as matrizes de cor das duas texturas. A multiplicação direta entre as variáveis tex1 e tex2 produz resultados menos precisos, pois multiplica os componentes de cor das duas texturas individualmente.

### Referencias 

Bard