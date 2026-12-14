COLEÇÃO TABLER ICONS EM BMP PARA DELPHI
========================================

Conteúdo
--------
Esta pasta contém 6.184 ícones Tabler, em dois estilos:

  outline  = ícones de contorno
  filled   = ícones preenchidos

Cada ícone foi convertido para BMP de 24 bits, com fundo branco, nos tamanhos:

  16x16, 24x24, 32x32 e 48x48

Total: 24.736 arquivos BMP.

Estrutura
---------

  outline\16x16\nome-do-icone.bmp
  outline\24x24\nome-do-icone.bmp
  outline\32x32\nome-do-icone.bmp
  outline\48x48\nome-do-icone.bmp
  filled\16x16\nome-do-icone.bmp
  filled\24x24\nome-do-icone.bmp
  filled\32x32\nome-do-icone.bmp
  filled\48x48\nome-do-icone.bmp

Os nomes foram preservados da coleção original e são descritivos em inglês,
por exemplo: arrow-left.bmp, camera.bmp, user-circle.bmp e brand-github.bmp.
O arquivo indice.csv lista estilo, tamanho, nome do arquivo e origem.

Uso no Delphi
-------------
Os BMPs são compatíveis com TBitmap, TImage e TImageList. Para usar o fundo
branco como transparência em componentes que suportam cor transparente, use
clWhite como TransparentColor/BkColor. Se o controle tiver fundo colorido,
considere aplicar transparência ou máscara no próprio Delphi.

Licença e origem
----------------
Os arquivos foram obtidos do pacote oficial @tabler/icons versão 3.46.0:
https://github.com/tabler/tabler-icons

Tabler Icons é distribuído sob a licença MIT. A licença completa está em
LICENSE_TABLER.txt e deve ser mantida quando a coleção for redistribuída.

Data de geração: 2026-09-16
