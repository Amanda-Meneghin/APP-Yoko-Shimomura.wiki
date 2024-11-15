# Telas APP

## Tela Inicial

### main.dart
- A tela inicial apresenta botões para navegar entre diferentes telas relacionadas a Yoko Shimomura, como "História", "Trabalhos", "Empresas" e "Descrição dos Personagens". Cada botão foi configurado usando dados da classe AppData, que armazena o título do aplicativo e uma lista de botões, cada um vinculado a uma rota específica. O aplicativo utiliza MaterialApp para definir a navegação entre as telas e inclui uma função para abrir o site oficial de Yoko Shimomura usando a biblioteca url_launcher.

![Captura de Tela (296)](https://github.com/user-attachments/assets/51cd36ff-1283-4850-b4df-59ca28bb7a20)
![Captura de Tela (297)](https://github.com/user-attachments/assets/95c3ea1d-b03b-4fc7-8d29-a6e590084cea)
![Captura de Tela (298)](https://github.com/user-attachments/assets/6eede45b-2d23-4740-b26b-225a9913de28)
![Captura de Tela (299)](https://github.com/user-attachments/assets/9d2b0618-8fa6-43a1-8a86-1b46eadb7090)

## Tela de História
- A tela HistoryScreen, é composta por um AppBar estilizado e um corpo que contém a imagem da compositora, apresentada em um CircleAvatar, seguida por um contêiner decorativo que exibe seu nome e biografia. A estrutura é organizada usando widgets de layout como Column, Container, e SizedBox para organizar os elementos.

### HistoryScreen.dart 

![Captura de Tela (300)](https://github.com/user-attachments/assets/fde97251-4bb2-43c1-8740-6fac88ebf1c9)
![Captura de Tela (301)](https://github.com/user-attachments/assets/d3294864-1378-47a6-96a9-194783db003f)
![Captura de Tela (302)](https://github.com/user-attachments/assets/f3dba5c9-4f97-4df4-8e19-c711468d7735)


## Tela de Trabalhos
- A tela WorksScreen utiliza a classe Work para armazenar dados sobre cada jogo, incluindo título, descrição, empresa criadora, data de lançamento, plataformas e uma imagem associada, onde são mantidos em uma lista chamada worksList. A tela WorksScreen, permite a navegação entre os jogos usando botões de seta para avançar e retroceder, atualizando o índice atual (currentIndex) conforme o usuário interage. A interface exibe uma imagem do jogo, título, descrição e informações adicionais em um contêiner estilizado, com o layout estruturado usando widgets como Column, Row, Container, e IconButton.

### WorksScreen.dart

![Captura de Tela (303)](https://github.com/user-attachments/assets/84587757-9342-4a6a-a76a-9a06df913092)
![Captura de Tela (310)](https://github.com/user-attachments/assets/ae074eb8-898f-465e-b252-90618bd3b342)
![Captura de Tela (306)](https://github.com/user-attachments/assets/a55e78da-8d16-4bbb-8bd9-518843098a23)
![Captura de Tela (307)](https://github.com/user-attachments/assets/7d1a762c-dfbd-47a0-8155-e523b3fba064)
![Captura de Tela (308)](https://github.com/user-attachments/assets/ab36e4c9-e11b-42dd-b539-9f01636d3963)
![Captura de Tela (309)](https://github.com/user-attachments/assets/ead5d1e5-1234-4089-ba86-326d432865ff)

## Tela de Empresas
- Nessa tela, os três códigos juntos criam uma interface que exibe informações sobre empresas e seus trabalhos, focando na compositora Yoko Shimomura. A navegação entre as telas permite ao usuário visualizar informações sobre as empresas e acessar detalhes específicos de cada uma, onde a tela de trabalhos também está conectada, permitindo acessar os jogos relacionados a Yoko Shimomura.

### CompaniesScreen.dart
- O código cria uma tela com navegação entre diferentes telas, permitindo o usuário para que ele acesse informações mais detalhadas sobre as empresas e seus jogos. A utilização de GestureDetector e Navigator.push permite que o usuário interaja com os elementos e navegue pelas telas.

![Captura de Tela (311)](https://github.com/user-attachments/assets/58f0f9e0-28d0-487d-8a6f-34cb6010ef5f)
![Captura de Tela (312)](https://github.com/user-attachments/assets/2b76870a-a098-4502-b169-1c4f816da152)
![Captura de Tela (313)](https://github.com/user-attachments/assets/606e05d8-75b4-414d-bbd4-6669f59554d4)

### company.dart 
- Este código é utilizado para instanciar os dados de empresas. As instâncias são criadas para serem utilizadas em telas como a CompanyDetailsScreen, onde as informações podem ser apresentadas de forma interativa.

![Captura de Tela (314)](https://github.com/user-attachments/assets/3285f7d3-aa23-476f-9d36-856041a359de)

### CompanyDetailsScreen.dart
- Este código cria uma tela interativa que exibe os detalhes das empresas, incluindo a logo e duas descrições em um layout simples. Ele utiliza recursos como navegação entre telas, widgets de layout como Container e Text

![Captura de Tela (315)](https://github.com/user-attachments/assets/a240de15-69ae-4ef1-aea3-7a656309f0f8)
![Captura de Tela (316)](https://github.com/user-attachments/assets/248038e0-f451-4119-8ff1-9c49648b6599)

## Tela de Descrição de Personagens
- Nessa tela, os dois códigos juntos criam uma interface que exibe informações sobre os personagens, onde mostra uma breve descrição de cada um deles.

### CharacterScreen.dart
- O código exibi uma lista de personagens, com imagem, nome e descrição. O uso de ListView.builder permite que a lista seja construída de forma dinâmica, onde todas as informações dos personagens estão dentro de um Container estilizado.

![Captura de Tela (317)](https://github.com/user-attachments/assets/9ca41fa4-0752-453c-b7ba-d213f3f6cc78)
![Captura de Tela (318)](https://github.com/user-attachments/assets/a8d47aee-9bfc-48a3-af42-3bc5ea1e7090)
![Captura de Tela (319)](https://github.com/user-attachments/assets/2aeace06-7e76-42a5-a428-5ae4abaa481a)

### Character.dart
- Neste código são armazenadas as informações dos personagens sendo seu nome, descrição e URL da imagem. Ele também cria uma lista chamada characters contendo instâncias de Character, cada uma representando um personagem específico com suas descrições e imagens associadas.

![Captura de Tela (320)](https://github.com/user-attachments/assets/f937b91c-1aa7-454c-8ecf-63dd96301a10)
![Captura de Tela (321)](https://github.com/user-attachments/assets/736b7c39-a3c1-4f01-8a39-3e90a6a81852)

# Resultado Final

## Tela Inicial

![Captura de Tela (281)](https://github.com/user-attachments/assets/56937e72-0ba1-4d84-bdcb-37b917092b14)

## História

![Captura de Tela (280)](https://github.com/user-attachments/assets/fb223d8e-dbcb-42b4-b807-a906064f7547)

## Trabalhos

![Captura de Tela (284)](https://github.com/user-attachments/assets/d1440b8a-e411-47c4-a041-e29e0cbbf2a0)
![Captura de Tela (285)](https://github.com/user-attachments/assets/95ae9867-2f45-4372-98a1-3a894ac88d83)
![Captura de Tela (286)](https://github.com/user-attachments/assets/a9a3b60e-2923-4ead-86fa-6f15ec50c3e5)
![Captura de Tela (287)](https://github.com/user-attachments/assets/e83f8e38-1f22-487a-8e8a-9882f4381eaf)
![Captura de Tela (289)](https://github.com/user-attachments/assets/00e3d5f6-287b-47b7-8475-935fece767ea)

## Empresas

![Captura de Tela (291)](https://github.com/user-attachments/assets/2ec1dc04-4539-4e63-aee6-d1ebdc6d9b9f)
![Captura de Tela (292)](https://github.com/user-attachments/assets/abeb229f-5c2e-4521-be18-948c1974685e)
![Captura de Tela (293)](https://github.com/user-attachments/assets/b43cdf5d-da5a-4d24-8e0c-8b2699df5eb9)

## Descrição dos Personagens

![Captura de Tela (294)](https://github.com/user-attachments/assets/ab5080ca-4e0a-4b4f-b01e-1225a44eb75d)
![Captura de Tela (295)](https://github.com/user-attachments/assets/d5624d9d-c75d-4f64-9041-5f2b7ff3dee2)