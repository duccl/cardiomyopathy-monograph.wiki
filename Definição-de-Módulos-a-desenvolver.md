# Divisão Projeto TCC2

Este arquivo contém as definições do que cada integrante do grupo ficará responsável a ser desenvolvido para o TCC2


# Diagrama (Refeito)
![enter image description here](https://lh3.google.com/u/0/d/1AQfJgOhOLM10NKIe2GpU2C-7KoN2zliP=w1304-h697-iv3)

## Tarefas

### Criação _dataset_ 
- Responsável - Kelvin
- Ação - Juntar todas imagens em uma estrutura de dados mais correta possível para o projeto. Além de construir todas questão de leitura e carga das imagens para memória.
 
### Seleção de exames
- Responsável - Kelvin
- Ação - Como no ACDC não temos somente imagens que são nosso _target_ será necessário remover exames que não são de Cardiomiopatia e sem Anomalia. É possível identificar tal indicador através do arquivo `.cfg` na pasta de cada exame de paciente.

### Geração de máscaras das imagens do INCOR
- Responsável - Todos
- Ação - No INCOR nós não possuímos as máscaras binárias das regiões de interesse, então iremos gerá-las por meio do arquivo fornecido pelo aluno de mestrado qual a Leila possui contato. Devemos marcar uma call para realizarmos isso juntos, para compreender o que está rolando e todos ficarem a par. Entendo que só rodar o código e segue a vida, no entanto devemos compreender como foi feito para documentar no trabalho.

### Normalização via q-Sigmoid
- Responsável - Gabriel
- Ação - Percorrer a estrutura que contém todas as imagens, e alterar cada pixel da imagem aplicando a q-Sigmoid

### _Data Augmentation_
- Responsável - Pedro
- Ação - Percorrer a estrutura que contém todas as imagens, e para cada imagem aplicar as transformações morfológicas definidas no trab e inserir na estrutura definida no passo 1.

### Treinar redes
- Responsável - Eduardo 
- Ação - Treinar separadamente a U-NET2D, RESNET-101 e treinar uma rede que irá ser responsável por aprender a selecionar a imagem de segmentação mais correta (seguindo sugestão da banca)

### Validar redes
- Responsável - Eduardo 
- Ação - Validar a U-NET2D, RESNET-101 através da métrica de DICE e HAUSDORF. E para cada imagem, gerar um novo dataset contendo essas métricas que será inputado na rede selecionadora para validar qual é a imagem mais correta (mais correta seria a que possui maior índice de DICE e menor índice de HAUSDORF)
