# As facilidades desse plugin

Foi desenvolvido para acelerar o processo de visualização de imagens, antes ocorrida em um de nossos projetos, assim foi desenvolvido uma plugin que faz todo o trabalho de abrir em um modal a imagem que se encontra dentro da tag < article > sendo ela podendo ser alterada em qualquer projeto. Apenas seguindo a semântica o que acontece é:
Quando o plugin encontra uma tag < img > dentro de uma tag < article > o mesmo insere um onclik com a função pegaSrc(this.src) assim todas as vezes que for clicado na imagem esse função por sua vez faz o trabalho de abrir a imagem em um modal.
