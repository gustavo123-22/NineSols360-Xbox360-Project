# Xbox 360 target (scaffold)

Esta pasta é um esqueleto de engenharia, não um port pronto.

## Importante

O projeto de origem compila para Android ARM64. O Xbox 360 é PowerPC Xenon. O backend gráfico original usa Vulkan/NVN traduzido; Xbox 360 requer uma implementação própria para a GPU Xenos e APIs da plataforma.

O `main.cpp` abaixo é apenas um ponto de entrada C++ independente para validar a organização do código. Ele não chama APIs do Xbox e não pode, sozinho, gerar um XEX.

## Build

Não há um comando de build universal incluído porque a instalação/versão exata do XSDK e seu compilador precisam ser confirmados. Configure `toolchain-xbox360.cmake` com os caminhos e flags documentados pela sua instalação real antes de habilitar a compilação.

Não copie bibliotecas `.so` ARM64 do Android para o Xbox 360.
