## 🔄️ Diagrama de Casos de Uso

![Diagrama de Casos de Uso](https://github.com/user-attachments/assets/f88f988a-ad53-4c6b-81c1-d2322a5cf1cb)

---

## 🔄️ Requisitos Funcionais X Casos de Uso
| Requisito | Caso de Uso | Título do RF |
|-----------|------------|--------------|
| RF01      | UC-01      | Cadastro |
| RF02      | UC-02      | Login |
| RF03      | UC-03      | Cadastro de Locais de Interesse |
| RF06      | UC-04      | Remoção de Locais Criados |
| RF04      | UC-05      | Sistema de Avaliações |
| RF05      | UC-06      | Filtragem de Busca |
| RF05      | UC-07      | Filtragem de Busca |
| RF08      | UC-08      | Recomendação de Locais por Proximidade |
| RF07      | UC-09      | Sistema de Navegação |
| RF10      | UC-09      | Solicitação de Permissão de Localização |
| RF13      | UC-10      | Cálculo do Raio de Distância |
| RF12      | UC-11      | Validação de Pontos Turísticos Oficiais |
| RF11      | UC-12      | Perfil Institucional da Prefeitura |


---

# Casos de Uso

---

| **Identificação** | UC-01 |
|-------------------|-------|
| **Função** | Criar uma conta com as informações de identificação |
| **Atores** | Turista / Morador da região |
| **Pré-condição** | Instalar o aplicativo |
| **Pós-condição** | Será criado uma conta para o Turista / Morador e ele será redirecionado para a tela de Login |
| **Fluxo principal** | 1. O Turista / Morador vai visualizar a tela de login com uma opção de se cadastrar.<br>2. O turista / morador deve clicar na opção de se cadastrar, sendo assim redirecionado para uma tela onde deverá preencher suas informações (nome, email, senha).<br>3. O turista / morador vai preencher as informações obrigatórias.<br>4. O turista / morador confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema redireciona o turista / morador de volta a tela de login. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 5a. Se o turista / morador não preencher os campos obrigatórios (nome, email, senha), o sistema exibe mensagem de erro destacando os campos faltantes.<br>O fluxo vai retornar ao passo 2 do fluxo principal. |

---

| **Identificação** | UC-02 |
|-------------------|-------|
| **Função** | Se identificar com as informações de usuário previamente cadastradas |
| **Atores** | Turista / Morador da região |
| **Pré-condição** | Usuário possuir um cadastro |
| **Pós-condição** | O turista/morador da região terá acesso às principais funcionalidades do aplicativo. |
| **Fluxo principal** | 1. O turista/morador da Região irá visualizar a tela de login.<br>2. Ele deverá preencher os campos de e-mail e senha.<br>3. O turista/morador da região irá confirmar o envio dos dados.<br>4. O sistema fará a validação com as informações presentes no banco de dados.<br>5. O sistema irá direcioná-lo para a tela inicial do aplicativo. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 4a. Se o turista/morador da região preencher os campos com informações que não estão contidas na base de dados, o sistema irá exibir um erro na tentativa de login.<br>O fluxo vai retornar ao passo 2 do fluxo principal. |

---

| **Identificação** | UC-03 |
|-------------------|-------|
| **Função** | Permite que o usuário registre um local que ele queira para as pessoas o conhecerem |
| **Atores** | Turista / Morador da região |
| **Pré-condição** | O turista/morador deve estar autenticado no sistema.<br>O sistema deve estar disponível para registro.<br>O turista/morador deverá ter autorizado a utilização da sua localização pelo sistema. |
| **Pós-condição** | O local é registrado na base de dados e um ponto interativo no mapa é criado com as suas informações. |
| **Fluxo principal** | 1. O turista/morador deverá clicar na opção de cadastro de ponto.<br>2. Será carregado um modal, com um formulário solicitando as informações para cadastro do local (Nome, localização, categoria).<br>3. O turista/morador deverá preencher as informações e submeter o formulário.<br>4. O sistema deverá pedir uma confirmação do cadastro.<br>5. O turista/morador confirma o envio.<br>6. O sistema valida as informações.<br>7. O sistema exibe uma mensagem de sucesso, fecha o modal e o ponto interativo é criado no mapa. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 3a. Se o turista/morador não preencher os campos obrigatórios (Nome, localização, categoria), o sistema exibe mensagem de erro destacando os campos faltantes.<br>O sistema retorna ao passo 2 do fluxo principal.<br><br>6a. O sistema deve validar se já existe um local com esse nome em até 100 metros da localização informada pelo turista/morador, caso exista o sistema deve exibir uma mensagem de erro.<br>O sistema retorna ao passo 2 do fluxo principal. |

| **Identificação** | UC-04 |
|-------------------|-------|
| **Função** | Permite que o usuário exclua um local criado por si próprio. |
| **Atores** | Turista/Morador da região |
| **Pré-condição** | O turista/morador deve estar autenticado no sistema.<br>O turista/morador deverá ter autorizado a utilização da sua localização pelo sistema.<br>O turista/morador deverá possuir pelo menos 1 (um) ponto de interesse criado. |
| **Pós-condição** | O sistema removerá do banco de dados as informações do local. |
| **Fluxo principal** | 1. O turista/morador acessa a funcionalidade “Remover Local”.<br>2. O turista/morador confirma a solicitação.<br>3. O sistema remove os dados do banco de dados.<br>4. O sistema remove o ponto interativo do mapa do local a ser excluído.<br>5. O sistema retorna a confirmação de remoção do local ao usuário. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | — |

---

| **Identificação** | UC-05 |
|-------------------|-------|
| **Função** | Permite ao usuário avaliar pontos interativos cadastrados pelos demais usuários |
| **Atores** | Turista/Morador da região |
| **Pré-condição** | O turista/morador deve estar autenticado no sistema.<br>O turista/morador deverá ter autorizado a utilização da sua localização pelo sistema.<br>Deve haver um ponto interativo cadastrado por algum outro turista/morador. |
| **Pós-condição** | O local terá sua nota média recalculada.<br>Aparecerá no local a nova nota média de avaliação e o comentário cadastrado pela pessoa. |
| **Fluxo principal** | 1. O turista/morador deverá clicar em algum dos pontos interativos disponíveis no mapa.<br>2. O turista/morador deverá selecionar a opção “Adicionar avaliação”.<br>3. O sistema deve carregar um modal com um formulário solicitando que o turista/morador selecione a nota (de 1 a 5) e informe o seu comentário.<br>4. O sistema valida as informações.<br>5. O sistema exibe uma mensagem de sucesso, fecha o modal, adiciona o comentário do turista/morador e exibe a nota recalculada. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 2a. Caso o turista/morador já tiver uma avaliação naquele local, visualizará um modal com a informação de que já avaliou aquele ponto e não poderá avaliar novamente.<br>Retorna ao passo 1 do fluxo principal.<br><br>4a. Em caso do comentário ter menos de 15 caracteres, o sistema retornará uma mensagem de erro.<br>Retorna ao passo 3 do fluxo principal. |

---

| **Identificação** | UC-06 |
|-------------------|-------|
| **Função** | Permite ao usuário pesquisar os locais existentes. |
| **Atores** | Turista/Morador da região |
| **Pré-condição** | O turista/morador deve estar autenticado no sistema.<br>O turista/morador deverá ter autorizado a utilização da sua localização pelo sistema. |
| **Pós-condição** | O sistema exibe para o usuário os locais que se enquadram na pesquisa dos mais próximos aos mais distantes. |
| **Fluxo principal** | 1. O turista/morador clica no ícone de pesquisa.<br>2. O turista/morador digita o nome do local desejado.<br>3. O sistema faz a busca e retorna os locais que se enquadram na busca. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | — |

---

| **Identificação** | UC-07 |
|-------------------|-------|
| **Função** | Dentro da busca o usuário pode selecionar um filtro e nichar os resultados |
| **Atores** | Turista/Morador da região |
| **Pré-condição** | O turista/morador deve estar autenticado no sistema.<br>O turista/morador deverá ter autorizado a utilização da sua localização pelo sistema. |
| **Pós-condição** | O sistema exibe para o usuário os locais que se enquadram na pesquisa dos mais próximos aos mais distantes. |
| **Fluxo principal** | 1. O turista/morador clica no ícone de pesquisa.<br>2. O turista/morador seleciona como filtro uma categoria desejada.<br>3. O sistema faz a busca e retorna os locais que se enquadram na busca. |
| **Fluxo Alternativo** | 2a. Além de selecionar um filtro, o usuário digita um termo a ser buscado.<br>Retorna ao passo 3 do fluxo principal. |
| **Fluxo Exceção** | — |

---

| **Identificação** | UC-08 |
|-------------------|-------|
| **Função** | O sistema irá fornecer recomendações de locais ao usuário baseado na proximidade. |
| **Atores** | Sistema |
| **Pré-condição** | O turista/morador deve estar autenticado no sistema.<br>O turista/morador deverá ter autorizado a utilização da sua localização pelo sistema.<br>O turista/morador deverá estar na tela de pesquisa. |
| **Pós-condição** | O sistema exibe os locais mais próximos à localização do usuário. |
| **Fluxo principal** | 1. O sistema irá calcular a distância do usuário aos locais.<br>2. O sistema exibe os 10 locais mais próximos em formato de lista para o usuário visualizar. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 1a. Caso não existam locais cadastrados, o sistema exibirá a mensagem: “Não existem locais ainda.” |

---

| **Identificação** | UC-09 |
|-------------------|-------|
| **Função** | O usuário consegue visualizar o mapa baseado na geolocalização dele e os locais cadastrados |
| **Atores** | Turista / Morador / Prefeitura |
| **Pré-condição** | O turista/morador/prefeitura deve estar autenticado no sistema. |
| **Pós-condição** | É possível visualizar o mapa e interagir com ele.<br>É possível visualizar os pontos interativos no mapa e interagir com eles. |
| **Fluxo principal** | 1. Após o login, o sistema deverá solicitar ao usuário o acesso à sua localização atual.<br>2. O turista/morador/prefeitura aceita que o sistema utilize sua localização.<br>3. O mapa e os pontos interativos são carregados, aproximando-se da latitude e longitude informada.<br>4. O turista/morador/prefeitura consegue mover o mapa, dar zoom, tirar zoom e clicar nos pontos para ver suas informações. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 2a. O turista/morador/prefeitura não aceitou o uso da localização.<br>2b. O aplicativo é fechado. |

---

| **Identificação** | UC-10 |
|-------------------|-------|
| **Função** | Permite que o usuário oficial possa editar os dados de pontos de interesse considerados oficiais. |
| **Atores** | Usuário oficial da prefeitura |
| **Pré-condição** | O usuário oficial da prefeitura deve estar autenticado no sistema.<br>Deve possuir algum local registrado como oficial da prefeitura a qual está associado. |
| **Pós-condição** | É possível editar informações como: nome, localização e categorias dos perfis oficiais da própria prefeitura. |
| **Fluxo principal** | 1. A prefeitura deve escolher o local que deseja editar.<br>2. A prefeitura deve clicar no botão “Editar Local”.<br>3. A prefeitura deve mudar os dados desejados.<br>4. O sistema irá atualizar os dados no banco de dados.<br>5. O sistema irá retornar uma confirmação de alteração dos dados. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 1a. Caso a prefeitura não possua nenhum local oficial, o sistema exibirá: “Nenhum local oficial atribuído a esta prefeitura existe.” |

---

| **Identificação** | UC-11 |
|-------------------|-------|
| **Função** | A prefeitura pode reconhecer aquele local como oficial, se tornando responsável por ele. |
| **Atores** | Prefeitura |
| **Pré-condição** | A prefeitura deve estar autenticada no sistema.<br>A prefeitura deverá ter autorizado a utilização da sua localização pelo sistema.<br>Deve haver um ponto interativo cadastrado por algum turista/morador. |
| **Pós-condição** | O ponto se torna da prefeitura e deixa de ser do usuário original. Apenas a prefeitura poderá gerenciar e editar suas informações. |
| **Fluxo principal** | 1. A prefeitura deve clicar sobre o ponto interativo no mapa que deseja tornar oficial.<br>2. Selecionar a opção “Oficializar”.<br>3. O sistema vai validar a oficialização.<br>4. O sistema exibe um selo de verificado no ponto oficial.<br>5. O sistema atribui aquele ponto à prefeitura no banco de dados. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | — |

---

| **Identificação** | UC-12 |
|-------------------|-------|
| **Função** | A prefeitura pode tornar o seu perfil como algo oficial dela mesma |
| **Atores** | Prefeitura |
| **Pré-condição** | A prefeitura deve estar autenticada no sistema.<br>A prefeitura deverá ter autorizado a utilização da sua localização pelo sistema. |
| **Pós-condição** | O perfil se torna oficial e pode oficializar locais e editar informações dos locais oficiais. |
| **Fluxo principal** | 1. A prefeitura deverá navegar até a opção “Oficializar”.<br>2. O sistema exibirá um modal com formulário solicitando as informações de Responsável e Órgão da prefeitura.<br>3. A prefeitura deve preencher e confirmar os dados.<br>4. O sistema vai validar os dados. |
| **Fluxo Alternativo** | — |
| **Fluxo Exceção** | 3a. Se a prefeitura não preencher os campos obrigatórios, o sistema exibirá mensagem de erro destacando os campos faltantes.<br>O fluxo retorna ao passo 2 do fluxo principal. |

