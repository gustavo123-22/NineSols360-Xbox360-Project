# NineSols360 — plano de port para Xbox 360

Este pacote contém o projeto Android original fornecido pelo usuário e uma estrutura inicial separada para investigação/adaptação ao Xbox 360.

## Estado real

- O código original é uma recompilação da versão Nintendo Switch para Android ARM64.
- O runtime original usa serviços Horizon/NVN e backend Vulkan/Android.
- Xbox 360 usa PowerPC Xenon e GPU Xenos; não é possível reutilizar diretamente o APK, `libmain.so`, bibliotecas ARM64 ou o backend Vulkan.
- Esta estrutura NÃO contém um port funcional, assets do jogo, código-fonte proprietário do jogo, nem um `default.xex`.
- Nenhum executável Xbox foi produzido nesta etapa.

## Pastas

- `original-android/`: cópia do ZIP original, preservada.
- `xbox360/src/`: ponto inicial para código específico do Xbox 360.
- `xbox360/platform/`: camada de plataforma a implementar.
- `xbox360/docs/`: análise de incompatibilidades e plano de trabalho.
- `.github/workflows/`: workflow de verificação estática da estrutura. Não gera XEX.

## Próximas etapas técnicas

1. Confirmar a licença e os requisitos do XSDK/toolchain usados.
2. Obter uma toolchain PowerPC/Xenon compatível e configurar um arquivo de toolchain CMake real.
3. Substituir a camada Android/Horizon por APIs compatíveis com Xbox 360.
4. Implementar backend gráfico específico para Xenos (não Vulkan).
5. Adaptar entrada, áudio, armazenamento, threads, memória e carregamento.
6. Só então tentar compilar e testar um executável `.xex` em hardware autorizado.

Use apenas dumps e recursos do jogo que você tenha direito de utilizar. Não distribua arquivos proprietários do jogo.
