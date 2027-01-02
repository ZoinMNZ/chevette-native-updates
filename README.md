# Chevette AMD Nativo

Canal de atualizações para Windows x64 e placas AMD Radeon.

## Versão de testes 1.0.6

[Baixar para Windows](https://github.com/ZoinMNZ/chevette-native-updates/releases/download/v1.0.6/chevette-win64.zip) · [Notas da versão](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.6) · [SHA-256](https://github.com/ZoinMNZ/chevette-native-updates/releases/download/v1.0.6/SHA256SUMS.txt) · [Código-fonte](https://github.com/ZoinMNZ/chevette-native-updates/releases/download/v1.0.6/chevette-source-v1.0.6.zip)

## Primeira instalação

1. Baixe `chevette-win64.zip` e confira a soma em `SHA256SUMS.txt`. Os executáveis desta versão não têm assinatura Authenticode.
2. Extraia a pasta `chevette-amd-1.0.6` em um local novo. Abra `chevette-native-launcher.exe` com o motor e os shaders ao lado.
3. Selecione a pasta do jogo e confira o caminho dos dados. Quem vem da 1.2.4 deve preservar a instalação anterior e usar uma cópia dos saves. Feche os dois programas antes de copiar arquivos.
4. Aguarde a preparação de shaders. A linha Nativo usa cache v2 e aprende combinações adicionais durante a partida. Deixe o motor criar o cache em vez de copiar o da 1.2.4.

A linha Nativo tem numeração própria. A migração da 1.2.4 é manual. Para conferir futuras versões, use a verificação de atualizações no launcher nativo.

## Histórico

| Versão | Mudanças |
| --- | --- |
| [1.0.6](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.6) | Otimiza argumentos gráficos, iluminação, streaming e preparação de pipelines nas Radeon. Em relação à 1.0.5, o motor calcula os intervalos das tabelas de recursos ao criar a assinatura e reaproveita o espaço nas tabelas densas. |
| [1.0.5](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.5) | Melhora o streaming, a gestão de VRAM e a apresentação de quadros nas Radeon. Em relação à 1.0.4, o motor prioriza leituras que bloqueiam a cena e distribui a descompressão entre os trabalhadores disponíveis. |
| [1.0.4](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.4) | Otimiza o streaming e os shaders de iluminação, asfalto e geometria nas Radeon. Em relação à 1.0.3, o motor divide leituras agrupadas conforme o volume de entrada e o trabalho de descompressão. |
| [1.0.3](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.3) | Otimiza a preparação de pipelines e a gestão de memória nas Radeon. O novo catálogo de 104.300 combinações complementa a lista aprendida no PC para reduzir pausas ao jogar. |
| [1.0.2](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.2) | otimizar tabelas, filas e pipelines e restaurar os painéis Gomo Em relação à 1.0.1, o motor prepara a estrutura das tabelas uma vez e atualiza apenas os grupos de constantes alterados quando é seguro. |
| [1.0.1](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.1) | O launcher mostra as etapas de preparação e só começa a contar o tempo de jogo após confirmação do motor. A preparação prioriza variantes que já atrasaram desenhos e limita o trabalho opcional sob pressão de memória. |
| [1.0.0](https://github.com/ZoinMNZ/chevette-native-updates/releases/tag/v1.0.0) | Primeira edição independente com DirectX 12, perfis AMD 8GB e AMD 16GB, ajustes personalizados, cache por console e suporte a FSR, XeSS e Kerosene. |

Consulte [todas as versões](https://github.com/ZoinMNZ/chevette-native-updates/releases) para obter os pacotes, o código-fonte correspondente e os testes pendentes.
