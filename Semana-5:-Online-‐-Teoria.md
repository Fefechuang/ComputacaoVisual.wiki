## Enunciado

Faça uma pesquisa em livros, artigos científicos e materiais de eventos de Computação Gráfica e Visão Computacional e procure pelo menos um trabalho em que as pessoas usaram o filtro de suavização (blur) como uma das etapas para resolver um problema nas áreas de Computação Gráfica ou Visão Computacional.

Descreva o problema, a solução do problema e como o uso do filtro de suavização ajudou na solução. Procure incluir imagens que mostram o processo durante a solução do problema.


## Pesquisa

Problema: Remoção de Ruído em Tomografias

Essas imagens possuem baixa qualidade pois estão contaminadas por ruídos, que são fenômenos estocásticos, onde não é possível prever seu acontecimento.  Essas imagens geralmente contêm ruído devido a várias fontes, como sensores imperfeitos e movimentos do paciente durante a aquisição da imagem.

Solução do Problema:

Dessa forma, foram pesquisadas e estudadas algumas técnicas de processamento de imagens para a suavização de ruídos. Começamos com uma imagem médica que contém ruído, tornando difícil a análise e diagnóstico preciso.

Aplicação de Filtro de Suavização (Blur): Para reduzir o ruído na imagem, aplicamos um filtro de suavização, como o filtro gaussiano. O filtro gaussiano substitui cada pixel na imagem pela média ponderada dos valores de seus pixels vizinhos, tornando os valores dos pixels mais uniformes e removendo os detalhes de alta frequência.

Resultado após Suavização: A imagem suavizada resultante terá menos ruído e uma aparência mais uniforme. Isso melhora a visibilidade das estruturas anatômicas na imagem.

Análise e Diagnóstico: A imagem suavizada é mais adequada para análise e diagnóstico por radiologistas ou outros profissionais de saúde. Os detalhes importantes são preservados, enquanto o ruído é reduzido, tornando mais fácil identificar patologias e fazer diagnósticos precisos.

Uso do Filtro de Suavização:

O uso do filtro de suavização ajuda na remoção do ruído da tomografia, melhorando a qualidade visual e facilitando a análise por especialistas. Isso é crucial em aplicações de tomografias, onde a precisão é essencial para o diagnóstico correto.

Aqui está uma representação visual simplificada do processo:

Imagem Original/Imagem após Suavização:


![tomografia ruido](https://github.com/Fefechuang/ComputacaoVisual/assets/101070455/39c9291f-a871-4a0f-9b27-51ee5be0d530)

A imagem suavizada mostra menos ruído e permite uma análise mais precisa por profissionais médicos. Note que esta é uma representação simplificada, e a aplicação real de filtros de suavização em imagens médicas é muito mais complexa e envolve considerações específicas de domínio e algoritmos avançados.



Fontes: https://repositorio.ufsm.br/bitstream/handle/1/24633/TG431_%20Romulo%20Marconato%20Stringhini.pdf?sequence=1&isAllowed=y